# Research: sources/linux/sound/drivers/opl4/opl4_local.h

## Purpose
`opl4_local.h` defines the private OPL4 register map, bit masks, core data structures, and cross-file function declarations for the OPL4 library and wavetable sequencer.

## Important APIs/data structures
- Register constants cover memory access, per-voice tone/pitch/level/misc/envelope/LFO banks, mixer controls, and status bits.
- `struct opl4_sound`, `struct opl4_region`, and `struct opl4_region_ptr` describe YRW801 wavetable program regions.
- `struct opl4_voice` tracks runtime voice allocation, MIDI owner, note, sound parameters, and cached register fields.
- `struct snd_opl4` is the device object with I/O ports, resources, locks, card, proc state, access mutex, sequencer client, MIDI channels, and voice lists.

## Control flow
The header itself has no runtime flow. It controls compile-time availability of proc helpers through inline no-ops when `CONFIG_SND_PROC_FS` is disabled and exposes sequencer/synth prototypes when source files are built.

## Dependencies
It depends on `<sound/opl4.h>` for public OPL4/OPL3 hardware constants and ALSA-facing declarations. The structures also rely on Linux list heads, resources, mutexes, spinlocks, and ALSA MIDI channel types through included headers.

## Integration points
All OPL4 implementation files include this header. It forms the internal contract between low-level access (`opl4_lib.c`), mixer/proc support, sequencer setup, wavetable synthesis, and YRW801 region data.

## Risks
Register constants are hardware ABI; incorrect values affect every OPL4 operation. The header exposes shared fields used under different locks, so lock ownership must remain consistent across source files. Conditional proc declarations must match Makefile inclusion.

## Test/build signals
Build coverage with proc enabled/disabled and sequencer enabled/disabled validates conditional declarations. Runtime validation is indirect: correct register constants are reflected by successful detection, mixer control behavior, proc memory reads, and wavetable playback.
