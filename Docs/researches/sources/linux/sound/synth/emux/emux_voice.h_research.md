# Research: sources/linux/sound/synth/emux/emux_voice.h

## Purpose
Declares internal EMUX function prototypes shared across the EMUX source files, plus conditional stubs/prototypes for raw effects, OSS sequencer, procfs, and hwdep support.

## Important APIs/data structures
- Sequencer prototypes include init/detach, port creation/reset, event input, usage count management, and virtual MIDI creation/deletion.
- Synth prototypes include voice initialization, MIDI note/control callbacks, sound-off/update helpers, and timer callback.
- Raw effect prototypes are present under `SNDRV_EMUX_USE_RAW_EFFECT`.
- NRPN/SysEx, OSS, proc, and hwdep prototypes connect the corresponding implementation files.
- `STATE_IS_PLAYING(s)` checks `SNDRV_EMUX_ST_ON` state bits.

## Control flow
- This header has no executable flow; it defines the internal call graph among EMUX compilation units.
- When `CONFIG_SND_PROC_FS` is disabled, inline no-op proc functions replace external declarations.

## Dependencies
- Includes Linux wait/sched and ALSA core plus `<sound/emux_synth.h>` for the public EMUX structures.

## Integration points
- Included by EMUX `.c` files as the local coordination header.
- The Makefile's optional object choices must align with the conditional declarations here.

## Risks
- Prototype drift between this header and implementation files would break the EMUX module build.
- Conditional feature gates must match Makefile conditions; otherwise callers may reference unavailable functions.
- `STATE_IS_PLAYING()` is a narrow state test, so callers must handle pending, released, locked, and off states explicitly.

## Test/build signals
- Build variants should cover procfs enabled/disabled, OSS enabled/disabled, and raw effect support enabled/disabled.
- Successful compilation of all EMUX objects is the primary signal that internal prototypes and feature gates remain synchronized.
