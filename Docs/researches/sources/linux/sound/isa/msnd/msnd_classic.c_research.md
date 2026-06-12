# Research: sources/linux/sound/isa/msnd/msnd_classic.c

## Purpose
`msnd_classic.c` is a thin compile-time wrapper that builds the shared MSND board driver in Classic mode. It defines `MSND_CLASSIC` and includes `msnd_pinnacle.c`, reusing the common board implementation with Classic-specific constants.

## Important APIs/Data Structures
This file declares no new functions or data structures. Its important API effect is the `MSND_CLASSIC` preprocessor symbol, which makes `msnd_pinnacle.c` include `msnd_classic.h`, choose Classic log/module names, use Classic DSP reset and memory selectors, and set `chip->type = msndClassic`.

## Control Flow
At compile time, the included driver body is specialized for Classic/Monterey/Tahiti. All runtime control flow comes from `msnd_pinnacle.c`: ISA matching, probing, reset, firmware upload, PCM/mixer attachment, and module registration.

## Dependencies
It depends entirely on `msnd_pinnacle.c` being written to support the `MSND_CLASSIC` configuration and on `msnd_classic.h` providing the card-specific constants selected by that path.

## Integration Points
The build system can create a separate Classic module from this wrapper. The resulting object integrates with the same common `msnd.c` PCM/DSP support and `msnd_pinnacle_mixer.c` mixer helper exports.

## Risks
Because the implementation is textually included, changes in `msnd_pinnacle.c` affect both Pinnacle and Classic builds. The source comments state Classic ALSA support was retained but untested/unfinished, so compile-time coverage may not imply functioning hardware behavior.

## Test/Build Signals
The primary signal is whether the Classic module compiles with `MSND_CLASSIC` defined. Runtime validation would require a Classic/Monterey/Tahiti card, firmware files named by `msnd_classic.h`, and successful ISA attach.
