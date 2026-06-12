# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/dell-wmi-sysman.h

## Purpose
This header is the shared contract for the Dell WMI system-management driver. It defines firmware GUIDs, shared data structures, sysfs helper macros, and cross-file function prototypes.

## Important APIs/data structures
Data models include `struct enumeration_data`, `struct integer_data`, `struct str_data`, `struct po_data`, and global `struct wmi_sysman_priv`. The header defines attribute type IDs, minimum ACPI package sizes, common property indexes, and macros for instance lookup, show callbacks, store callbacks, and ACPI type checking.

## Control flow
The macros generate repetitive sysfs control flow: resolve a kobject to an instance ID, show cached properties, validate stores, and call `set_attribute()`. Function prototypes connect common sysman initialization, per-type population/cleanup, BIOS attribute setting, password setting, and buffer construction.

## Dependencies
It depends on WMI, device, module, kernel, and capability headers. It assumes all sysman C files link into one object so they can share `wmi_priv`.

## Integration points
Every Dell sysman component includes this header. It also defines the GUIDs used by the per-type WMI blocks and the set/password WMI interfaces.

## Risks
The generated `get_instance_id()` loops use `<= instances_count`, which requires careful allocation bounds. The macros centralize behavior, so bugs in validation/store generation affect all attribute types.

## Test/build signals
Build signals include clean expansion of the macros in enum, integer, string, and password-object files and successful resolution of all declared cross-file functions.
