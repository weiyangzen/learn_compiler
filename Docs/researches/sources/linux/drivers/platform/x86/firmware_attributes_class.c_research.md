# Research: sources/linux/drivers/platform/x86/firmware_attributes_class.c

## Purpose
This small helper module defines and registers a shared Linux device class named `firmware-attributes` for platform firmware attribute drivers.

## Important APIs/data structures
It defines `const struct class firmware_attributes_class = { .name = "firmware-attributes" }` and exports it with `EXPORT_SYMBOL_GPL`.

## Control flow
Module init calls `class_register()` for the exported class. Module exit calls `class_unregister()`.

## Dependencies
It depends on the device class core and module infrastructure.

## Integration points
Drivers such as Dell WMI sysman create class devices under this shared class, giving user space a common `/sys/class/firmware-attributes/` namespace.

## Risks
Consumers must ensure this class provider is available before creating class devices. Since the class object is exported, mismatched build/link configuration can break dependent modules.

## Test/build signals
Build signals are successful GPL symbol export and dependent module linkage. Runtime signal is presence of `/sys/class/firmware-attributes` after module load.
