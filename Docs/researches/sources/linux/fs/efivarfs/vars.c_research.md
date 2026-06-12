# Research: sources/linux/fs/efivarfs/vars.c

## Purpose
This file provides efivarfs firmware-variable enumeration, validation, name conversion, deletion, get, size, and atomic set-then-size helpers. It centralizes policy for which known EFI variables are safe and how their payloads are validated.

## Important APIs/Data Structures
Public APIs include `efivar_init`, `efivar_entry_delete`, `efivar_entry_size`, `__efivar_entry_get`, `efivar_entry_get`, `efivar_entry_set_get_size`, `efivar_validate`, `efivar_variable_is_removable`, and `efivar_get_utf8name`. The static `variable_validate` table associates EFI vendor GUIDs and names or wildcard patterns with payload validators.

## Control Flow
Validation helpers inspect boot-order arrays, load options, device paths, 16-bit integers, and ASCII strings. `efivar_get_utf8name` converts UTF-16 variable names to UTF-8, appends a GUID string, and replaces slash characters. `efivar_init` locks EFI variable iteration, repeatedly calls `efivar_get_next_variable`, optionally detects duplicate firmware variables, and invokes a caller-supplied callback. Entry operations acquire the EFI variable lock, call firmware get/set helpers, and translate EFI statuses to Linux errors. `efivar_entry_set_get_size` validates payload, sets the variable, records whether the set succeeded, then queries the new size to detect append, overwrite, or deletion.

## Dependencies
The file depends on EFI runtime variable APIs imported from the `EFIVAR` namespace, UCS-2 conversion helpers, GUID comparison, hex parsing, locking from efivar core, and kernel memory allocation.

## Integration Points
`super.c` uses `efivar_init` and name conversion to populate and resync dentries. `inode.c` uses removability policy during create and initial dentry creation. `file.c` uses entry get/set/delete helpers for user-visible file operations.

## Risks
Firmware bugs are explicitly handled, including duplicate variables and bounded name buffers, but iteration remains dependent on runtime service behavior. Validation policy affects boot-critical variables; accepting malformed data can brick boot paths, while rejecting valid firmware-specific data can break legitimate writes. Atomic set/get relies on the EFI variable lock spanning both operations.

## Test/Build Signals
Signals include validation of Boot/Driver variables, rejection of malformed device paths and load options, duplicate-variable detection during enumeration, delete treating `EFI_NOT_FOUND` as success, and write paths returning `-EINVAL`, `-ENOSPC`, or converted EFI errors appropriately.
