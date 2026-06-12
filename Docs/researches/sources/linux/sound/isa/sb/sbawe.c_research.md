# Research: sources/linux/sound/isa/sb/sbawe.c

## Purpose
This file is a tiny build wrapper that turns the shared SB16 card driver implementation into the Sound Blaster AWE variant. It defines `SNDRV_SBAWE` and includes `sb16.c`.

## Important APIs/data structures
- `SNDRV_SBAWE` selects AWE-specific code paths inside `sb16.c`.
- The included implementation enables the AWE module description, device name, PnP ID table, and optional EMU8000 wavetable support when the sequencer configuration allows it.

## Control flow
There is no independent runtime control flow in this file. The C preprocessor expands `sb16.c` with `SNDRV_SBAWE` defined, so all probe, PnP, ISA, mixer, PCM, and module init/exit behavior comes from `sb16.c` under AWE conditionals.

## Dependencies
The file depends entirely on `sources/linux/sound/isa/sb/sb16.c` and the headers and optional features that file includes. In AWE mode, `sb16.c` may also depend on EMU8000 and sequencer support.

## Integration points
The wrapper creates the separate `sbawe` ISA/PnP driver identity while sharing the SB16 implementation. It is used by the build system as a distinct compilation unit rather than maintaining a duplicate AWE driver.

## Risks
Any change to `sb16.c` can affect both SB16 and AWE builds, but AWE-only branches may not be exercised by SB16 testing. Include-based reuse also means local symbols in `sb16.c` are compiled in a different macro context.

## Test/build signals
The main build signal is that this compilation unit produces an AWE-flavored module with AWE PnP IDs and `DEV_NAME` set to `sbawe`. Runtime signals are successful EMU8000 creation when `awe_port` is valid and fallback SB16 behavior when wavetable support is absent or disabled.
