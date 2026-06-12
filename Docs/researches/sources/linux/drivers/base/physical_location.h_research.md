# Research: sources/linux/drivers/base/physical_location.h

## Purpose
This header provides the public interface for device physical-location support and hides ACPI-specific availability behind compile-time guards.

## Important APIs/Data Structures
- `bool dev_add_physical_location(struct device *dev);`
- `extern const struct attribute_group dev_attr_physical_location_group;`
- `#ifdef CONFIG_ACPI` selects the real declarations.
- `#else` provides a stub `dev_add_physical_location()` that returns `false` and an empty attribute-group definition.

## Control Flow
- There is no runtime logic beyond the inline stub.
- Build-time configuration decides whether users of the header get the real ACPI-backed interface or a no-op fallback.
- The fallback preserves call-site simplicity by letting callers invoke the helper unconditionally.

## Dependencies
- Depends only on `struct device` from `<linux/device.h>`.
- Couples directly to the implementation in `physical_location.c` when `CONFIG_ACPI` is enabled.

## Integration Points
- Used by driver-core or subsystem code that wants to attach physical-location metadata without sprinkling local `#ifdef CONFIG_ACPI` blocks.
- The exported attribute-group symbol is intended to be added to device sysfs groups when `dev_add_physical_location()` succeeds.

## Risks
- The non-ACPI fallback defines an empty `attribute_group`; callers must still avoid assuming any attributes will exist.
- Because the stub always returns `false`, code that treats physical-location support as mandatory would mis-handle non-ACPI builds.

## Test/Build Signals
- The main signal is build behavior across `CONFIG_ACPI=y` and `CONFIG_ACPI=n`.
- Call-site verification should confirm that unconditional use of the header compiles in both configurations and that non-ACPI builds degrade to no-op behavior cleanly.
