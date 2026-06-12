# Research: sources/linux/sound/synth/emux/emux_proc.c

## Purpose
Adds a procfs text report for EMUX wavetable synth state when ALSA proc support is enabled.

## Important APIs/data structures
- `snd_emux_proc_init()` creates a card proc entry named `wavetableD<device>`.
- `snd_emux_proc_info_read()` prints device name, port count, sequencer addresses, use counter, max/allocated voices, memory stats, and soundfont stats.
- `snd_emux_proc_free()` releases the proc entry.

## Control flow
- Registration creates a read-only text proc entry and stores `emu` as private data.
- Reads take `emu->register_mutex`, then optionally take `emu->sflist->presets_mutex` while printing soundfont counters.
- Free removes the entry and clears `emu->proc`.

## Dependencies
- ALSA info/proc API and EMUX public state.
- Soundfont list counters and utility memory availability.
- Built only when `CONFIG_SND_PROC_FS` selects `emux_proc.o`.

## Integration points
- Called by `snd_emux_register()` and `snd_emux_free()` through prototypes or stubs in `emux_voice.h`.
- Provides user-visible diagnostics for sequencer addresses and soundfont memory.

## Risks
- The debug block for individual voice internals is compiled out with `#if 0`, limiting troubleshooting detail.
- Proc output assumes `emu->portptrs` and `emu->sflist` remain valid while protected by the register mutex.

## Test/build signals
- With `CONFIG_SND_PROC_FS`, a registered EMUX device should expose `wavetableD<index>`.
- Read output should include ports, addresses, voice counts, memory size/available, and soundfont counters when present.
