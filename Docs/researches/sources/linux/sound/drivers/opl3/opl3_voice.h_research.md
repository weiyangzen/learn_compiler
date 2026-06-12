# Research: sources/linux/sound/drivers/opl3/opl3_voice.h

## Purpose
`opl3_voice.h` is the private cross-file interface for the OPL3 synth implementation. It shares sequencer lifecycle helpers, MIDI event handlers, drum helpers, OSS hooks, register-map state, and module parameters across the OPL3 source files.

## Important APIs/data structures
- Declares synth lifecycle functions from `opl3_seq.c`.
- Declares MIDI operation callbacks from `opl3_midi.c`.
- Declares volume/timer helpers shared with drum support.
- Declares drum setup/switch functions from `opl3_drums.c`.
- Conditionally declares or no-ops OSS setup helpers.
- Exposes `snd_opl3_regmap`, `use_internal_drums`, and `opl3_ops`.

## Control flow
This header has no runtime control flow, but it controls compile-time connectivity. When `CONFIG_SND_SEQUENCER_OSS` is disabled, callers compile against empty OSS macros. When enabled, the real OSS functions are linked through `opl3_oss.o`.

## Dependencies
The header depends on `<sound/opl3.h>` for `struct snd_opl3`, MIDI channel types, constants, and FM definitions used by function signatures.

## Integration points
All OPL3 synth implementation files include this header instead of duplicating private declarations. It is the boundary between low-level OPL3 library code, sequencer support, MIDI translation, drum handling, and optional OSS emulation.

## Risks
Because it exposes globals, mismatches between Makefile conditionals and config guards can produce unresolved symbols. Signature changes must be coordinated across all OPL3 source files. The no-op OSS macros hide disabled functionality at compile time, so runtime code must not assume OSS objects exist.

## Test/build signals
Build matrix coverage should include sequencer OSS enabled and disabled. Header correctness is signaled by clean builds of `snd-opl3-lib` and `snd-opl3-synth` under OPL2/OPL3 and OPL4-selected configurations.
