# Research: sources/linux/drivers/firmware/efi/efibc.c

## Purpose
This file implements EFI Bootloader Control, a reboot notifier that writes EFI variables understood by compatible bootloaders to request a one-shot boot entry and record the reboot reason.

## Important APIs/Data Structures
The key helper is `efibc_set_variable()`, which writes UCS-2 EFI variables under `LINUX_EFI_LOADER_ENTRY_GUID`. `efibc_reboot_notifier` hooks reboot and shutdown events. `MAX_DATA_LEN` caps the one-shot entry string copied from the reboot command.

## Control Flow
`module_init(efibc_init)` requires EFI `SetVariable` runtime support, then registers the reboot notifier. On reboot/shutdown, the notifier writes `LoaderEntryRebootReason` as `reboot` or `shutdown`. If a reboot command string exists, it converts up to 511 bytes to UCS-2 and writes `LoaderEntryOneShot`.

## Dependencies
Dependencies include EFI runtime variable services, reboot notifier infrastructure, UCS-2 strings, memory allocation, and module support.

## Integration Points
The Kconfig symbol `EFI_BOOTLOADER_CONTROL` builds this module. Bootloaders that honor `LoaderEntryOneShot` and `LoaderEntryRebootReason` consume the variables on the next boot.

## Risks
Firmware variable writes can fail, and errors are logged but notifier flow continues. The reboot command is byte-copied into UCS-2 without full UTF-8 decoding. The module does nothing if `SetVariable` runtime support is unavailable.

## Test/Build Signals
Build requires `CONFIG_EFI_BOOTLOADER_CONTROL` and `UCS2_STRING`. Runtime tests should reboot with a command argument and confirm the two EFI variables are set, then verify notifier unregister on module unload.
