# Research: sources/linux/sound/isa/opti9xx/opti93x.c

## Purpose
`opti93x.c` is a wrapper that builds the shared OPTi implementation in OPTi93x mode. It defines `OPTi93X` and includes `opti92x-ad1848.c`.

## Important APIs/Data Structures
The file declares no standalone APIs or structures. The `OPTi93X` preprocessor symbol enables support for 82C930/82C931/82C933 hardware IDs, indirect MC register access, OPTi93x mixer controls, custom WSS interrupt handling, dual DMA, OPTi93x PnP IDs, and module description.

## Control Flow
All runtime behavior comes from `opti92x-ad1848.c`. In this variant, detection iterates the 82C93x hardware range, configures indirect controller access, creates WSS with `WSS_HW_OPTI93X`, installs `snd_opti93x_interrupt()`, replaces WSS mixer controls with OPTi93x-specific controls, and registers through ISA or PnP.

## Dependencies
It depends on the shared implementation compiling cleanly with `OPTi93X` set and on the Makefile mapping `CONFIG_SND_OPTI93X` to `snd-opti93x.o`.

## Integration Points
The generated module integrates with ALSA WSS, MPU-401, OPL3, ISA, and PnP. The OPTi93x-specific interrupt path updates playback and capture periods directly from OPTi93x status bits.

## Risks
This variant has the most compile-time divergence from the base source, including separate mixer, interrupt, PnP, and indirect-register paths. Any changes in the shared file need variant build coverage to avoid hidden `OPTi93X` regressions.

## Test/Build Signals
Primary signal is successful build of `snd-opti93x.o`. Runtime signals include valid indirect MC read/write tests, custom IRQ handling, WSS PCM creation with `WSS_HW_OPTI93X`, and presence of OPTi93x mixer controls.
