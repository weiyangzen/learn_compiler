# Research: sources/linux/drivers/gpib/hp_82335/Makefile

## Purpose
This Makefile builds the HP 82335 GPIB interface driver when the related configuration option is enabled.

## Important APIs/Data Structures
The build artifact is `hp82335.o`, selected by `CONFIG_GPIB_HP82335`.

## Control Flow
Kbuild conditionally appends `hp82335.o` to the directory object list. There is no custom build control.

## Dependencies
The Makefile depends on `CONFIG_GPIB_HP82335`. The source requires common GPIB and TMS9914 support, but those dependencies are external to this file.

## Integration Points
When built, `hp82335.o` registers the `hp82335` GPIB interface with the common layer.

## Risks
Configuration must ensure required common and TMS9914 support is available. The Makefile does not constrain legacy ISA/memory-mapped hardware availability.

## Test/Build Signals
A build with `CONFIG_GPIB_HP82335` enabled should compile `hp82335.c` and resolve common GPIB, TMS9914, IO memory, and IRQ symbols.
