# Research: sources/linux/drivers/firmware/efi/efi-pstore.c

## Purpose
This file registers EFI variables as a pstore backend for crash logs and console records. It reads, writes, and erases pstore records using variables under `LINUX_EFI_CRASH_GUID`.

## Important APIs/Data Structures
The central object is `struct pstore_info efi_pstore_info` with `open`, `close`, `read`, `write`, and `erase` callbacks. Module parameters are `record_size` and `pstore_disable`. Variable names use `dump-type...` formats parsed into `struct pstore_record` fields.

## Control Flow
Initialization checks EFI variable write support, honors `pstore_disable`, enforces a minimum record size, allocates the pstore buffer, and calls `pstore_register()`. Reads enumerate EFI variables with `efivar_get_next_variable()`, filter by crash GUID, parse names, and fetch contents. Writes format a UCS-2 variable name and call locked set-variable APIs. Erase deletes the stored variable name saved in `record->priv`.

## Dependencies
Dependencies include pstore, efivar APIs and locking, UCS-2 conversion, EFI status conversion, module parameters, and EFI variable namespace import.

## Integration Points
The EFI Makefile builds this from `CONFIG_EFI_VARS_PSTORE`. The module aliases `platform:efivars`, and generic EFI variable registration in `efi.c` provides the backend operations.

## Risks
EFI variable storage is small and firmware-dependent. Some firmware rejects large variable-name buffers, so enumeration uses a conservative 512-byte name buffer. Runtime toggling `pstore_disable` calls init/exit paths. Write locking returns `-EBUSY` when efivars are in use.

## Test/Build Signals
Build requires `CONFIG_EFI_VARS_PSTORE` and `PSTORE`. Runtime signals include pstore backend registration, crash log variables named `dump-type...`, successful enumeration after reboot, and correct disable/enable behavior through the module parameter.
