# Research: sources/linux/drivers/phy/apple/Makefile

## Purpose
This Makefile connects the Apple PHY Kconfig symbol to the actual object build for the Apple Type-C PHY driver.

## Important APIs/Data Structures
The file uses the kernel build variables `obj-$(CONFIG_PHY_APPLE_ATC)` and `phy-apple-atc-y`. `phy-apple-atc.o` is composed from `atc.o`.

## Control Flow
When `CONFIG_PHY_APPLE_ATC` is enabled, Kbuild includes `phy-apple-atc.o` in the directory build. The composite object rule then compiles and links `atc.o` into that module/built-in object.

## Dependencies
The build dependency is the Kconfig symbol defined in the adjacent `Kconfig`. Source-level dependencies are in `atc.c`; this Makefile does not add conditional subobjects or feature flags.

## Integration Points
This file is the build-system bridge from `PHY_APPLE_ATC` to `sources/linux/drivers/phy/apple/atc.c`. The resulting module name matches the Kconfig help text.

## Risks
Because the driver is a single composite object, any future split of ATC code must update `phy-apple-atc-y`. A mismatch between Kconfig help and object naming would affect module loading expectations, but the current mapping is consistent.

## Test/Build Signals
The main signal is that `CONFIG_PHY_APPLE_ATC=m` produces `phy-apple-atc.ko`, and built-in selection links the same object into the kernel image.
