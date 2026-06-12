# Research: sources/linux/drivers/firmware/google/coreboot_table.h

## Purpose
Declares the internal driver model contract for coreboot table consumers.

## Important APIs/data structures
`coreboot_device` embeds `struct device` plus a union of coreboot table entry views. `coreboot_driver` wraps probe/remove callbacks, `device_driver`, and a coreboot tag id table. Macros provide module registration helpers.

## Control flow
No runtime logic beyond inline conversion and registration macros. Drivers declare `coreboot_driver` instances and use `module_coreboot_driver()`.

## Dependencies
Includes `linux/coreboot.h` for table entry layouts and Linux device model types.

## Integration points
Included by all tag-specific coreboot drivers and by `coreboot_table.c`.

## Risks
The union overlays raw table bytes with typed views, so consumers must bind only to tags with matching structure sizes and layouts.

## Test/build signals
Compile coverage occurs whenever any coreboot table consumer builds.
