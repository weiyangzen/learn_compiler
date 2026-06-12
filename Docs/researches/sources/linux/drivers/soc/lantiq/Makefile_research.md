# Research: sources/linux/drivers/soc/lantiq/Makefile

## Purpose
This Makefile always includes the Lantiq FPI bus driver object when the Lantiq SoC directory is built.

## Important APIs and Data Structures
The build rule is `obj-y += fpi-bus.o`.

## Control Flow
Kbuild unconditionally includes `fpi-bus.o` for this directory. Runtime device matching in the driver controls whether it has an effect.

## Dependencies
The rule depends on higher-level build selection for the Lantiq SoC directory.

## Integration Points
It integrates `fpi-bus.c` into the kernel so the `lantiq,xrx200-fpi` platform driver is registered.

## Risks
Because the object is unconditional within the directory, the C driver must remain safe on systems without matching DT nodes.

## Test and Build Signals
The object should compile whenever this directory is built, and nonmatching systems should see no probe.
