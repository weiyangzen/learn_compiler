# Research: sources/linux/scripts/mod/devicetable-offsets.c

## Purpose
`devicetable-offsets.c` generates sizes and field offsets for all device-id structures used by `MODULE_DEVICE_TABLE()`.

## Important APIs/Data Structures
Macros `DEVID()` and `DEVID_FIELD()` expand to Kbuild `DEFINE()` records. The file enumerates USB, PCI, OF, ACPI, platform, input, virtio, CPU, auxiliary, cdx, coreboot, and many other device-id structs from `linux/mod_devicetable.h`.

## Control Flow
`main()` emits compile-time constants for each structure size and selected fields. Kbuild turns the resulting assembly into `devicetable-offsets.h`.

## Dependencies
It depends on `linux/kbuild.h`, `linux/mod_devicetable.h`, target compiler layout, and the Makefile offsets rule.

## Integration Points
`file2alias.c` includes the generated header to parse target object data from the host, avoiding host ABI assumptions.

## Risks
Any new device-id table type or field layout needed by alias generation must be added here and to `file2alias.c`. Missing offsets cause wrong alias decoding or compile failures.

## Test/Build Signals
Successful generation produces `SIZE_*` and `OFF_*` constants consumed during `modpost` host-tool compilation.
