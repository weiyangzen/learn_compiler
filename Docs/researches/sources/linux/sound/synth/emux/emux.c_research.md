# Research: sources/linux/sound/synth/emux/emux.c

## Purpose
Provides core allocation, registration, and teardown for an ALSA EMUX wavetable synth instance. It bridges hardware-specific callbacks to soundfont loading, hardware-dependent devices, sequencer ports, virtual MIDI, proc info, and voice initialization.

## Important APIs/data structures
- `snd_emux_new()` allocates and initializes `struct snd_emux`, locks, client defaults, use-time counter, and timer.
- `snd_emux_register()` attaches a configured `snd_emux` to an ALSA card, allocates voices, creates the soundfont list, initializes hwdep, voices, sequencer, optional OSS sequencer, virtual MIDI, and proc.
- `snd_emux_free()` reverses registration and releases timers, interfaces, soundfonts, voices, name, and the `snd_emux` object.
- `sf_sample_new()`, `sf_sample_free()`, and `sf_sample_reset()` forward soundfont sample operations to `emu->ops`.

## Control flow
- Hardware driver allocates with `snd_emux_new()`, fills required fields such as `hw`, `max_voices`, `ops`, and memory header, then calls `snd_emux_register()`.
- Registration validates mandatory state, allocates shared structures, and exposes user/kernel interfaces in a fixed order.
- Teardown shuts down the timer first, then removes external interfaces before freeing internal storage.

## Dependencies
- ALSA core and EMUX public declarations from `<sound/emux_synth.h>`.
- Soundfont APIs (`snd_sf_new`, `snd_sf_free`) and utility memory supplied elsewhere in the EMUX module.
- Internal prototypes from `emux_voice.h`.

## Integration points
- Exports `snd_emux_new`, `snd_emux_register`, and `snd_emux_free` for hardware-specific EMUX users.
- `emu->ops` is the hardware boundary for sample allocation/free/reset and voice operations.
- Conditional OSS and proc support follows build configuration.

## Risks
- Error paths in `snd_emux_register()` return early without fully unwinding prior allocations in all cases; callers may need to call `snd_emux_free()` only when registration succeeded.
- Required fields are validated minimally; missing hardware callbacks can surface later through synth or soundfont paths.
- Timer lifetime must stay synchronized with pending note-off handling in `emux_synth.c`.

## Test/build signals
- Build should export the three public symbols.
- A hardware driver registration smoke test should create hwdep, sequencer ports, virmidi if configured, and proc info if enabled.
- Teardown should be tested with active voices to confirm timer shutdown and interface detach order.
