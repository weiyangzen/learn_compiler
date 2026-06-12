# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/bioscfg.c

## Purpose

`bioscfg.c` is the core of the HP BIOS Configuration Driver. It creates the firmware-attributes device, enumerates BIOS attribute instances from HP WMI GUIDs, builds sysfs kobjects, dispatches population to type-specific modules, and owns global lifecycle cleanup.

## Important APIs/Data Structures

- Global `struct bioscfg_priv bioscfg_drv` stores the firmware class device, `attributes` and `authentication` ksets, per-type arrays, SPM/Sure Start state, `pending_reboot`, and the driver mutex.
- Buffer helpers `hp_get_integer_from_buffer()`, `hp_get_string_from_buffer()`, and `hp_get_common_data_from_buffer()` parse WMI buffer-format attributes.
- `hp_convert_hexstr_to_str()` decodes package-format hex strings.
- `hp_get_wmiobj_pointer()` and `hp_get_instance_count()` query WMI blocks and counts.
- `hp_init_bios_attributes()` iterates each GUID instance and routes ACPI package or buffer data to the proper attribute module.
- `hp_add_other_attributes()` adds synthetic SPM and Sure Start objects not directly enumerated from normal BIOS attribute GUIDs.

## Control Flow

Module init first verifies the base BIOS GUID and set-BIOS-setting GUID, registers the WMI interface, creates the firmware-attributes class device, then creates `attributes` and `authentication` ksets. It adds `pending_reboot`, enumerates string, integer, enumeration, ordered-list, and password attributes by GUID, then adds SPM under authentication and Sure Start under attributes. Each enumerated WMI instance is read until no object is returned. Packages are decoded from hex strings, buffers from UTF-16/integer streams, duplicate names are skipped, and the type-specific populate routine creates that attribute's sysfs group. Exit removes all groups and kobjects, frees arrays, unregisters ksets, unregisters the class device, and unregisters the WMI interface.

## Dependencies

The file depends on ACPI/WMI, the firmware attributes class, NLS UTF-16 conversion, sysfs/kobject APIs, and every hp-bioscfg attribute module through prototypes in `bioscfg.h`.

## Integration Points

The primary integration point is `/sys/class/firmware-attributes/hp-bioscfg/`, with `attributes/`, `authentication/`, and `pending_reboot`. It integrates with `biosattr-interface.c` for writes and query helpers, and with each `*-attributes.c` file for per-type data parsing and sysfs group creation.

## Risks

Firmware can return malformed packages or buffers; the parser clamps counts but must preserve buffer alignment and bounds. Per-attribute failures are logged and often do not abort overall init, so partial sysfs trees are expected. Global mutable state and shared `kobj_attribute` mode updates require careful locking and sequencing. Duplicate names are silently ignored after a debug log.

## Test/Build Signals

Build requires all hp-bioscfg objects and `FW_ATTR_CLASS`. Runtime validation should check module load on HP systems with both required GUIDs, creation of `pending_reboot`, population of attribute directories, correct duplicate handling, safe unload cleanup, and `KOBJ_CHANGE` emission when a physical-presence setting or SPM key write sets `pending_reboot`.
