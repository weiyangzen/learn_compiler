# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/Makefile

## Purpose
This Makefile defines the composite object for the Dell WMI system-management BIOS attributes driver when `CONFIG_DELL_WMI_SYSMAN` is enabled.

## Important APIs/data structures
The build target is `dell-wmi-sysman.o`. Its object list includes `sysman.o`, per-attribute handlers for enumeration, integer, string, and password object attributes, plus BIOS attribute and password interface objects.

## Control flow
There is no runtime control flow. At build time, Kbuild links the listed objects into one module/object, allowing them to share global symbols such as `wmi_priv` and helper functions declared in `dell-wmi-sysman.h`.

## Dependencies
It depends on Kbuild, `CONFIG_DELL_WMI_SYSMAN`, and all listed C files being present and compatible with the common header.

## Integration points
The linked object participates in the platform-x86 Dell build and registers WMI drivers and firmware-attributes class devices from its component source files.

## Risks
Omitting any listed object would break cross-file symbols such as `set_attribute()`, `populate_enum_data()`, or password interface registration.

## Test/build signals
The primary signal is successful Kbuild resolution of `dell-wmi-sysman-y` symbols under `CONFIG_DELL_WMI_SYSMAN=m` or `=y`.
