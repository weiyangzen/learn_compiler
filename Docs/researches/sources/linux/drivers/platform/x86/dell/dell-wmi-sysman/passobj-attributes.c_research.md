# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/passobj-attributes.c

## Purpose
This file implements Dell BIOS password-object sysfs attributes, including password presence, min/max lengths, current password staging, and new password writes.

## Important APIs/data structures
`wmi_priv.po_data[]` stores password object names and length bounds. The sysfs group exposes `is_enabled`, `min_password_length`, `max_password_length`, write-only `current_password`, write-only `new_password`, `role`, and `mechanism`.

## Control flow
`populate_po_data()` validates ACPI package elements, stores the object metadata, and creates the authentication sysfs group. `is_enabled_show()` re-queries the password object WMI block for current password-set status. `current_password_store()` copies a provided Admin or System password into `wmi_priv` staging buffers. `new_password_store()` strips newline, checks size, and calls `set_new_password()` for the kobject name.

## Dependencies
It depends on the password WMI set interface in `passwordattr-interface.c`, shared sysman macros, and WMI password-object GUID data.

## Integration points
Password object directories are created under the sysman `authentication` kset rather than the regular attributes kset. The staged password state is consumed by both attribute setting and password changing paths.

## Risks
Current passwords are stored in plaintext kernel memory in global buffers. Min/max password length is left to firmware for current password validation, while new password length only checks `MAX_BUFF` before invoking firmware.

## Test/build signals
Runtime validation includes `Admin` and/or `System` authentication directories, readable `is_enabled`, correct `role` values, and firmware responses when writing `current_password` then `new_password`.
