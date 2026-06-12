# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/sysman.c

## Purpose
This is the core Dell WMI sysman module. It creates `/sys/class/firmware-attributes/dell-wmi-sysman`, discovers Dell BIOS attribute WMI instances, constructs per-attribute kobjects, and provides shared buffer/error helpers.

## Important APIs/data structures
Global `wmi_priv` stores all shared sysman state, including class device, ksets, WMI devices, attribute caches, password buffers, pending-change state, and mutex. Shared helpers include `populate_string_buffer()`, `calculate_string_buffer()`, `calculate_security_buffer()`, `populate_security_buffer()`, `map_wmi_error()`, `get_wmiobj_pointer()`, `get_instance_count()`, and `strlcpy_attr()`.

## Control flow
Module init first verifies the system is Dell/Alienware by OEM DMI strings, registers BIOS set and password WMI interfaces, creates the firmware-attributes class device, creates `attributes` and `authentication` ksets, adds top-level `reset_bios` and `pending_reboot`, then calls `init_bios_attributes()` for enum, integer, string, and password-object GUIDs. `init_bios_attributes()` iterates WMI instances, validates package shape, rejects duplicates, creates a kobject per attribute name, and delegates per-type population. Exit and error paths call `release_attributes_data()` and unregister WMI interfaces.

## Dependencies
It depends on the shared firmware attributes class, WMI query APIs, DMI, sysfs/kobject/kset APIs, NLS UTF-8 to UTF-16 conversion, and all sysman per-type/interface files.

## Integration points
This file is the central coordinator for the sysman composite object and is the parent for all per-attribute sysfs files. It consumes per-type functions and exposes shared helpers to them.

## Risks
Initialization is all-or-nothing: a failure in any attribute type tears down the whole sysman interface. Attribute instance iteration stops when WMI query returns NULL, so firmware holes in instance numbering may hide later attributes. Password/security buffers use plaintext authentication.

## Test/build signals
Runtime signals are creation of the firmware-attributes class device, populated `attributes` and `authentication` directories, readable `pending_reboot`, functional `reset_bios`, and clean teardown on module unload.
