# Research: sources/linux/drivers/gpib/eastwood/Makefile

## Purpose
This Makefile enables the Fluke/Eastwood GPIB driver module when the corresponding kernel configuration option is selected.

## Important APIs/Data Structures
The build artifact is `fluke_gpib.o`, selected by `CONFIG_GPIB_FLUKE`.

## Control Flow
Kbuild conditionally appends `fluke_gpib.o` to the object list. There is no custom build logic or composite object list in this file.

## Dependencies
The file depends on the Kbuild configuration symbol `CONFIG_GPIB_FLUKE`. The compiled source depends on common GPIB and NEC7210 infrastructure, but this Makefile does not express those details directly.

## Integration Points
When built, `fluke_gpib.o` registers platform and GPIB interfaces from `fluke_gpib.c`. It is expected to be built alongside or load after the common GPIB module.

## Risks
The Makefile is minimal and does not encode dependency selection. Configuration must ensure that required common and NEC7210 support is available.

## Test/Build Signals
A kernel build with `CONFIG_GPIB_FLUKE` enabled should compile `fluke_gpib.c` into `fluke_gpib.o` and resolve its common GPIB, DMAengine, platform-device, and NEC7210 symbols.
