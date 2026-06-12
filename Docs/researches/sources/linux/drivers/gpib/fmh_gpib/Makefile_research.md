# Research: sources/linux/drivers/gpib/fmh_gpib/Makefile

## Purpose
This Makefile builds the FMH GPIB core driver when the relevant kernel configuration is enabled.

## Important APIs/Data Structures
The build artifact is `fmh_gpib.o`, selected by `CONFIG_GPIB_FMH`.

## Control Flow
Kbuild conditionally appends `fmh_gpib.o` to the directory object list. There is no custom generation or composite-object logic.

## Dependencies
The file depends on Kbuild and `CONFIG_GPIB_FMH`. Source-level dependencies are handled by the C file and kernel configuration outside this Makefile.

## Integration Points
When built, the object registers platform, PCI, and GPIB interfaces implemented in `fmh_gpib.c`.

## Risks
The Makefile does not declare or enforce dependencies on common GPIB, NEC7210, DMAengine, PCI, or platform support. Configuration must ensure those are present.

## Test/Build Signals
A build with `CONFIG_GPIB_FMH` enabled should compile `fmh_gpib.c` into `fmh_gpib.o` and resolve common GPIB, NEC7210, platform, PCI, MMIO, and DMA symbols.
