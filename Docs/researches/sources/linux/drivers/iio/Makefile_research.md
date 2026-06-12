# Research: sources/linux/drivers/iio/Makefile

## Purpose
This Makefile maps top-level IIO Kconfig symbols to core object files and recurses into all IIO device-class subdirectories. It is the build entry point for the Industrial I/O subsystem.

## Important APIs/Data Structures
- `obj-$(CONFIG_IIO) += industrialio.o` builds the aggregate IIO core object.
- `industrialio-y` always includes `industrialio-core.o`, `industrialio-event.o`, and `inkern.o`.
- Conditional `industrialio-$(CONFIG_...)` additions include buffer, trigger, and ACPI support.
- Separate `obj-$(CONFIG_...)` lines build configfs, GTS helper, software device/trigger, triggered event, and backend helper modules.
- `obj-y += accel/` and similar lines always recurse into category subdirectories, where per-driver Kconfig symbols decide actual objects.

## Control Flow
Kbuild evaluates the selected configuration symbols, assembles `industrialio.o` from its required and conditional components, builds optional standalone IIO helper objects, and descends into each IIO class directory. Subdirectories contribute no objects unless their own `obj-*` expressions match selected symbols.

## Dependencies
- Kbuild object aggregation semantics.
- Symbols defined in `drivers/iio/Kconfig`.
- Source files in the IIO core and subdirectories, including `drivers/iio/accel/Makefile`.

## Integration Points
- Couples top-level IIO configuration to compiled objects.
- Makes accelerometer and other sensor-class directories part of the IIO build tree.
- Aligns with driver modules that import IIO namespaces or depend on core buffer/trigger functionality.

## Risks
- Removing unconditional subdirectory recursion can hide selected drivers.
- Misaligning object names with Kconfig/module names causes unresolved build targets or missing modules.
- Core object composition must stay synchronized with public IIO APIs expected by drivers.

## Test/Build Signals
- `CONFIG_IIO=y/m` should compile `industrialio.o`.
- Enabling `CONFIG_IIO_BUFFER`, `CONFIG_IIO_TRIGGER`, or `CONFIG_ACPI` should add the corresponding core object to `industrialio.o`.
- Enabling accelerometer symbols should cause compilation through the `accel/` subdirectory.
