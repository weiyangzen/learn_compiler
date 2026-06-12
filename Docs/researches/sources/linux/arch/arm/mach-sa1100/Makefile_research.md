# Research: sources/linux/arch/arm/mach-sa1100/Makefile

## Purpose
Architecture-local build manifest that decides which board, power-management, and helper objects from `mach-sa1100` enter the final kernel image.

## Important APIs/Data Structures
- object selection rules: CONFIG_SA1100_ASSABET->assabet.o, CONFIG_ASSABET_NEPONSET->neponset.o, CONFIG_SA1100_COLLIE->collie.o, CONFIG_SA1100_H3600->h3600.o h3xxx.o, CONFIG_SA1100_JORNADA720->jornada720.o, CONFIG_SA1100_JORNADA720_SSP->jornada720_ssp.o, CONFIG_PM->pm.o sleep.o, CONFIG_SA1100_SSP->ssp.o

## Control Flow
Kbuild evaluates the `obj-*` assignments against the active configuration and adds the matching objects to the ARM machine archive, so flow here is build-graph selection rather than runtime execution.

## Dependencies
- build dependencies are expressed through `CONFIG_*` gated object lists

## Integration Points
- directly controls whether the referenced objects are linked into the machine support archive

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Build-time changes may appear harmless but can remove entire machine implementations or PM objects from the image without immediate compiler errors.

## Test/Build Signals
- Primary signal is whether `make ARCH=arm` links the expected machine objects when the matching `CONFIG_*` options are enabled.
- Breakage usually appears as undefined references or unexpectedly absent board code in the final image.
