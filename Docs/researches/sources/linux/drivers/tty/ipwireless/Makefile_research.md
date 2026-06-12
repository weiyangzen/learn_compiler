# Research: sources/linux/drivers/tty/ipwireless/Makefile

## Purpose
This Makefile defines the build composition for the IPWireless 3G PCMCIA driver.

## Important APIs/data structures
The key build variables are `obj-$(CONFIG_IPWIRELESS) += ipwireless.o` and `ipwireless-y := hardware.o main.o network.o tty.o`. They declare a single composite module/object built from hardware, main, network, and tty components.

## Control flow
When `CONFIG_IPWIRELESS` is enabled, Kbuild builds `ipwireless.o`. The `ipwireless-y` assignment controls which object files are linked into that composite object.

## Dependencies
It depends on Kbuild conventions and the `CONFIG_IPWIRELESS` configuration symbol. The listed object files are peer source files in the same driver directory.

## Integration points
This file is the build entry point connecting `hardware.c` with the driver's main, network, and tty layers. The public hardware APIs declared in `hardware.h` are linked into the same composite object.

## Risks
Adding source files without updating `ipwireless-y` would omit code from the driver. Removing or renaming any listed object without updating this Makefile would break the build.

## Test/build signals
Build signals are that enabling `CONFIG_IPWIRELESS` compiles and links `hardware.o`, `main.o`, `network.o`, and `tty.o` into `ipwireless.o` without unresolved symbols.
