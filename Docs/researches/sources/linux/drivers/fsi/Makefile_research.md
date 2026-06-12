# Research: sources/linux/drivers/fsi/Makefile

## Purpose
This Makefile maps FSI Kconfig symbols to the object files built into the kernel or modules.

## Important APIs/Data Structures
Each `obj-$(CONFIG_...)` line associates one config option with one object: core, master drivers, SCOM, SBEFIFO, OCC, and I2CR SCOM.

## Control Flow
There is no runtime control flow. Kbuild evaluates enabled configuration symbols and includes the corresponding object files in the build.

## Dependencies
The file depends on the symbols declared in `drivers/fsi/Kconfig`. It assumes source files with matching basenames exist in the same directory.

## Integration Points
`fsi-core.o` is built whenever `CONFIG_FSI` is enabled. Master and client objects are added conditionally and register platform, I2C, or FSI drivers at module/init time.

## Risks
Incorrect symbol-to-object mapping would silently omit a driver or include an unintended one. Object order is simple and does not express runtime dependency ordering beyond Kbuild/module loading.

## Test/Build Signals
Build logs or generated `.o` files should reflect the enabled `CONFIG_FSI*` options. A missing object or unresolved symbol during link indicates a Makefile/config mismatch.
