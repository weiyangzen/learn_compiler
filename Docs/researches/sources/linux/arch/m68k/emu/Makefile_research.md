# Research: sources/linux/arch/m68k/emu/Makefile

## Purpose
This Makefile defines the emulated m68k support objects built for the `arch/m68k/emu` directory. It always includes NatFeat core support and conditionally includes block, console, and Ethernet NatFeat drivers.

## Important APIs/Data Structures
- `obj-y += natfeat.o`: unconditional Native Features support.
- `obj-$(CONFIG_NFBLOCK) += nfblock.o`
- `obj-$(CONFIG_NFCON) += nfcon.o`
- `obj-$(CONFIG_NFETH) += nfeth.o`

## Control Flow
There is no runtime logic. At build time, NatFeat support is always compiled for the emulator directory, and optional feature drivers are selected by their Kconfig symbols.

## Dependencies
The file depends on Kbuild and on the emulator-side Native Features ABI being meaningful only when the rest of the m68k emulation environment selects this directory.

## Integration Points
It is the build-time integration layer for ARAnyM/NatFeat support. New emulator-side device drivers must be added here to link into the kernel.

## Risks
Optional modules depend on the unconditional `natfeat.o` base. Removing or misordering entries would cause link failures or missing runtime NatFeat plumbing.

## Test/Build Signals
- Successful build means the expected NatFeat driver objects are compiled according to config.
- Runtime validation belongs to the respective driver files.
- There are no tests in the Makefile itself.
