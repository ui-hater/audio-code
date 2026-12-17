# Changelog

## 0.3.1

Security:

- Online play: nobody can fill a host's (or client's) memory or keep it busy any more.
  - Clients get 5 seconds in total to say hello, and at most 64 may be on their way in. The
    oldest one makes room, so idle connections cannot lock players out.
  - Messages before the hello are limited to 64 KB. Packets sent before the game let a client
    in end the connection.
  - A connection whose packets the game does not handle in time is read more slowly (4 MB may
    wait). One that does not read what it is sent is closed (after 32 MB).
  - Answers to pings nobody sent are ignored, and one busy connection can no longer hold up
    its own sending.
- `Packet::float`, `vec2` and `vec3` give zero for infinite and invalid numbers, which another
  player could send to silence the sound or break the physics.
- Speech removes control characters. Names, chat and kick reasons from other players could
  contain escape sequences that control the terminal of a dedicated server.
- Values filled into translated texts are not searched for placeholders again, so a player
  called `{points}` cannot change a text.
- Dependencies updated in `Cargo.lock` because of security advisories: `curve25519-dalek`
  5.1.0, `ctutils` 0.4.9, `url` 2.5.9, `rustix` 1.1.6. In your own game, run `cargo update`.
- The documentation says plainly that a player can replace an encrypted save by a plain one.

Fixed:

- Online play
  - A packet over 1 MB was not dropped but closed the connection.
  - Quitting the game waits briefly (at most a second) until the others were told. They often
    saw `Lost` instead of `Left` or `Closed`.
  - On a client, packets that arrive together with `Connected` come one frame later, so the
    scene that the game switches to gets them.
  - `close` right after `kick` produced an event in the next session.
  - A server that only sends pings cannot keep `join` waiting for ever.
  - Empty names become `"Player"`.
- Storage
  - Saving writes a new file and then replaces the old one, so a crash or a full disk cannot
    destroy the save.
  - A save file that exists but cannot be read (locked, no permission) is no longer
    overwritten; `load_error` reports it.
  - A second broken file does not replace the first `<file>.broken`.
  - Spaces at the start of a value are kept, keys with spaces around them are found again,
    `add` no longer overflows, and a byte order mark from an editor is ignored.
- Engine
  - `ctx.quit()` in the first scene's `start` did not call `end` or save the storage. The same
    happened with Command+Q on macOS.
  - Physics rates above about 480 steps per second, or low frame rates, ran in slow motion.
  - Keys pressed just before the window lost the focus stayed down, and releasing one of two
    held shift keys released both.
- Sound
  - Fading out a paused sound never ended it, and music stopped while loading could be heard
    briefly.
  - `seek` on music that is still loading works.
  - `play_tone` no longer keeps every tone in memory.
  - A sound with an invalid position or pitch no longer silences everything else.
- Speech: what is said while no speech output is found yet is printed instead of lost, and a
  closed console does not crash the game.
- UI
  - Holding Enter or Escape no longer answers the next menu or dialog as well.
  - Two widgets opened in the same frame: the lower one announces its title.
  - `Confirm` ignores the first letter when both answers start with the same one.
  - Sliders do not crash with swapped limits, and the limit can always be reached.
- `Interval::tick` reports missed intervals only once, as documented.
- `GearChanged` with gear 0 is reported when the engine stops.
- Physics event order no longer varies between runs, and `move_by` ignores invalid distances.
- `random::int` accepts its limits in either order, and `normalize_angle` never gives 360.
- The README asked for version 0.1 of the crate.
- Linux: sound works again when ALSA's `default` device points at the hardware that
  PipeWire or PulseAudio already holds. The engine now tries the `pipewire` and `pulse`
  ALSA devices first and falls back to the next device if one fails to open.

## 0.3.0

- Online play (`audio_code::net`, `ctx.net`): `host(port)`, `join(address)` (port optional,
  default `net::DEFAULT_PORT` = 7777), `close`, `kick`, `send`, `send_all`,
  `send_all_except`
- `Packet`: a kind plus typed values (numbers, `bool`, text, `Vec2`, `Vec3`, `PeerId`,
  bytes) with lenient getters (`int`, `float`, `bool`, `text`, `vec2`, `vec3`, `peer`,
  `bytes`) that never panic; text converts into a packet without values
- `NetEvent` (`Connected`, `Message`, `Disconnected`) for one frame, with the helpers
  `joined`, `left`, `messages`, `received(kind)`, and the new `Scene::on_net` callback
- Player names (`set_name`, `name`), ids (`PeerId`, `id`), `players`, `player_count`,
  round trip time (`ping`), `is_host`, `is_client`, `is_joining`, `is_online`, `port`,
  `Net::local_ip`
- The host only lets in clients of the same game (engine title) and version
  (`set_version`), up to `set_max_players` (default 32). Everything runs on background
  threads, both sides ping every second and close silent connections after 10 seconds.
- `Reason` says why a connection ended; `Lang::describe_reason` speaks it in English or
  German (new `net.*` keys)
- `Engine::run_server` / `run_server_fn`: a dedicated server without window or sound, with
  console speech and a saved storage
- Connections are WebSockets (`tungstenite`): they pass firewalls that only allow web
  traffic and can run behind a web server. `join` also takes `ws://` and `wss://` URLs.
- Always encrypted: an X25519 key exchange per connection, then XChaCha20-Poly1305 with one
  key per direction and counting nonces. Changed, repeated or missing messages close the
  connection.
- New default feature `tls`: `wss://` with certificate checks (rustls with ring, Mozilla
  root certificates), for servers behind a web server with a TLS certificate
- `Error::Net`
- `online` example, `docs/online.md`, `docs/api-reference/net.md`

## 0.2.1

- prism is no longer linked statically. It is built as a shared library, so games ship
  `prism.dll` (Linux: `libprism.so`, macOS: `libprism.dylib`) next to the executable.

## 0.2.0

- Translations (`audio_code::lang`, `ctx.lang`): one `lang/<code>.txt` file per language
  with `key = text` lines, `{name}` placeholders and `.one` / `.other` plurals;
  `ctx.tr`, `ctx.tr_with`, `Lang::get`, `format`, `plural`, `plural_with`, `has`,
  `add_text` (for `include_str!`), `insert`, `load_dir`, `languages`, `name`
- Start language: the player's choice saved by `ctx.set_language`, then
  `Engine::language`, then the system language (via `sys-locale`), then the fallback
  (`Lang::set_fallback`, default English); `Engine::lang_dir` (default `"lang"`, also
  looked up in macOS app bundles)
- Missing keys fall back to the fallback language, then to the key itself with a warning
  printed once
- The engine's own texts are translated, with English and German built in: menu item
  states, text fields, character names, yes/no answers, menu positions; `ctx.describe`,
  `Lang::describe_position`, `direction_name` and `describe_speed` in the current
  language; all keys can be overridden (list in `docs/translations.md`)
- `UiContext::lang` for custom widgets, `MenuItem::describe_in`; `Confirm` answers follow
  the current language unless set with `labels`
- `docs/translations.md` and `docs/api-reference/lang.md`

## 0.1.0

First version.

- `Engine`, `Scene`, `Context`: game loop with a scene stack and shared data
- Audio: real-time mixer, 3D positioned sounds (panning, distance, muffling behind the
  listener), looping, pitch, fades, music with cross fades and background loading, volume
  groups, file lookup with caching, generated sounds
- Speech via prism (`prism` feature, default on, uses the `prismer` bindings, linked statically) with console fallback, message history and braille
- Virtual UI: menus (buttons, checkboxes, sliders, choices, text fields, labels), messages,
  yes/no dialogs, text input, built-in interface sounds, custom widgets
- Physics: boxes and spheres; fixed, dynamic, kinematic and sensor bodies; gravity,
  collision and sensor events, `move_by`, ray casts and spatial queries
- Time: delta, time scale and pause, named scheduler, `Timer`, `Cooldown`, `Interval`
- Input: pressed / held / released, custom key repeat, typed text, layout aware letters
- winit window backend, optional wxDragon backend (`wxdragon` feature)
- macOS support: speech through VoiceOver announcements or the system voice
  (`AVSpeechSynthesizer`) without prism (`macos` feature, default on)
- Voices: `Speech::voices`, `set_voice`, `reset_voice`, `voice` and the `Voice` type
- macOS app bundles: sounds are also found in `Contents/Resources`, saves go to
  `~/Library/Application Support/<title>/`; `scripts/macos_app.py` builds a universal `.app`
- `bell_catcher` example: a small complete game with a voice menu
- `Synth` for designing clicks and effects in code; `Audio::register` accepts synths
- Custom UI sounds: `Ui::set_sound`, `Ui::set_sound_data`, `UiSounds::with/without`,
  `Menu::sound`, new `Wrap` and `Typing` sound slots
- Physics: `EARTH_GRAVITY`, `Engine::gravity`, `World::jump`, `World::apply_force`, mass and
  momentum exchange, terminal velocity (`max_speed`), `Landed` event, pushable bodies and
  moving platforms that carry bodies
- Easier game code:
  - `audio_code::run(title, closure)` / `Engine::run_fn` for games without a scene struct
  - shortcuts on `Context`: `speak`, `play`, `play_at`, `pressed`, `held`, `once`
  - `ctx.follow(body)`: the listener follows a body's position and facing
  - `ctx.loop_on`, `ctx.play_on`, `ctx.attach`: sounds follow bodies and stop when removed
  - levels from text maps: `World::build_level`, `Level::point(s)`
  - `Body::facing`, `World::turn`, `move_forward`, `strafe`, `describe`, `distance`
  - event shortcuts: `landed`, `collided`, `entered`, `entered_tag`, `left`, `triggered`
  - `Input::axis` and `Input::movement`
  - `ctx.storage`: key-value saving, written on quit (`Engine::save_file`)
  - cheat sheet in `docs/cheatsheet.md`
- Detailed README with an explained example game, and `docs/architecture.md` explaining
  the internals; README code blocks are compiled as doc tests
- Synthetic key presses on window focus are ignored
- Vehicles (`audio_code::vehicle`, optional per body): `Body::car`, `Body::truck`,
  `Body::with_vehicle` and `Vehicle` with weight and cargo (`load`, `max_load`), top and
  reverse speed, engine and brake force, grip, rolling resistance, engine braking and air
  drag, speed dependent steering, automatic gears with rpm and `engine_pitch`, handbrake,
  reverse on the brake pedal, engine on/off, fuel tank and odometer; `ctx.drive`,
  `ctx.horn`, `ctx.start_engine`, `ctx.stop_engine`; automatic engine, shift and crash
  sounds; `World::vehicle`, `vehicle_mut`, `weight`, `speed`, `crashed`, `gear_changed`;
  events `PhysicsEvent::Crashed` and `PhysicsEvent::GearChanged`; `driving` example and
  `docs/vehicles.md`
- Optional save encryption: `Engine::encrypt_save(secret)`, `Storage::open_encrypted`,
  `Storage::set_encryption`, `Storage::is_encrypted` (XChaCha20-Poly1305, key from the
  secret via SHA-256). Plain saves are converted on the next save; unreadable files are kept
  as `<file>.broken` and reported by `Storage::load_error`
- API reference in `docs/api-reference/`: every public function with its signature, defaults
  and an example, one page per module
- Menu music: `Menu::music` loops a track while the menu is open, submenus keep it, and the
  previous music comes back when it closes; `Widget::music` for custom widgets,
  `Audio::music_name`
- Menus no longer say "2 of 5" by default; turn it on with `Menu::positions(true)`
- Docs explain what the numbers mean: units, defaults and typical values for body settings,
  sound volume, pitch, distance and rolloff (with tables), synth frequency and decay, menu
  sliders and choices; the physics guide explains body kinds, which setup to use for top
  down games and platformers, the ways to move a body and what happens in one step
- Full 3D: bodies have a `pitch` (look up or down) with `World::tilt`, `set_pitch`,
  `look_at` and `move_up`; `move_forward` follows the pitch; `Audio::set_listener_3d` and
  `listener_pitch`, and `ctx.follow` passes the pitch on; sounds below the listener are a
  little dull and quieter, sounds above stay clear; `describe` adds heights ("4 meters
  above", "directly below"); `math::forward_3d`, `up_3d`, `elevation`, `look_at`;
  `Input::movement_3d`; `MoveResult` and `RayHit` in the prelude; new `flight` example
- `docs/3d.md` explains what `vec3(x, y, z)` means, directions, angles and 3D games
