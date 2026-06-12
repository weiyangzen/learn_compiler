# Research: sources/linux/drivers/dio/Makefile

## Purpose
Declares the object list for the DIO bus support code. It builds the bus scanner, driver-registration layer, and sysfs support into the kernel.

## Important APIs/data structures
- `obj-y := dio.o dio-driver.o dio-sysfs.o`

## Control flow
No runtime logic exists here. Kbuild always compiles and links all three translation units into the kernel image for architectures that include this directory.

## Dependencies
- Kbuild.
- The three sibling source files listed in the object set.

## Integration points
- Couples bus enumeration (`dio.c`), driver binding (`dio-driver.c`), and sysfs exposure (`dio-sysfs.c`) into one subsystem build product.

## Risks
- Because the objects are unconditional within this Makefile, higher-level directory selection must be correct; there is no local config gate here.

## Test/build signals
- Build signal: the DIO subsystem should link only if the architecture includes this directory.
- Build signal: symbol providers such as `dio_register_driver` and `dio_bus_type` come from this object set.
