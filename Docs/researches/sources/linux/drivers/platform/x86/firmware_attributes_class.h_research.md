# Research: sources/linux/drivers/platform/x86/firmware_attributes_class.h

## Purpose
This header declares the shared firmware attributes device class for platform firmware-attribute drivers.

## Important APIs/data structures
It declares `extern const struct class firmware_attributes_class;` behind the `FW_ATTR_CLASS_H` include guard.

## Control flow
There is no runtime control flow. Including drivers use the declaration when creating devices in the class.

## Dependencies
It depends on `<linux/device/class.h>` for `struct class`.

## Integration points
`dell-wmi-sysman/sysman.c` includes this header and passes `&firmware_attributes_class` to `device_create()`.

## Risks
The header only declares the class; consumers still need the implementation object/module selected in the build.

## Test/build signals
Compile-time validation is successful inclusion by firmware attribute drivers and link-time resolution against `firmware_attributes_class`.
