# Research: sources/linux/arch/x86/platform/efi/efi.c

## Purpose
`efi.c` is the common x86 EFI control plane. It validates firmware tables, imports and sanitizes the EFI memory map, removes problematic MMIO reservations from e820, constructs the runtime virtual map, and exposes selected EFI table addresses to the rest of the kernel and sysfs.

## Important APIs/data structures
- Global table pointers such as `efi_fw_vendor`, `efi_runtime`, `efi_config_table`, and `efi_setup`.
- `efi_memblock_x86_reserve_range()`: early EFI memmap import and reservation.
- `efi_init()`: main x86 EFI discovery and validation entrypoint.
- `efi_map_regions()` and `__efi_enter_virtual_mode()`: common runtime-map construction path.
- `efi_attr_*` sysfs attributes and `efi_is_table_address()`: exported metadata helpers.

## Control flow
Early setup imports the bootloader-provided memmap, optionally converts it into e820 entries, and reserves the backing storage. Later `efi_init()` validates the system table, reuses or parses configuration tables, checks runtime support, cleans invalid memmap entries, removes large EFI MMIO ranges from e820, and optionally prints the map. `efi_enter_virtual_mode()` then chooses either kexec reuse or fresh virtual-mode entry, builds the runtime memmap, switches firmware into virtual mode, installs native or thunked runtime callbacks, and finally tightens runtime mapping permissions.

## Dependencies
It depends on generic EFI table parsing, memblock and e820 management, width-specific backends in `efi_32.c` or `efi_64.c`, x86 boot parameters, sysfs attribute support, and optional UV-specific EFI table parsing.

## Integration points
This file is the center of x86 EFI initialization and runtime enablement. It feeds e820, the EFI core, runtime-service dispatch, kexec reuse paths, and sysfs visibility.

## Risks
It translates between firmware and kernel views of memory, so errors can reserve the wrong RAM, lose runtime mappings, or pass invalid virtual maps back to firmware. Its workaround logic for MMIO/e820 conflicts is also firmware-behavior dependent.

## Test/build signals
Runtime signals include EFI system-table reports, invalid memmap warnings, MMIO e820 removal logs, runtime-mode failure messages, and sysfs visibility of EFI table attributes.
