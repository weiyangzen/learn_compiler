# Research: sources/linux/drivers/firmware/efi/fdtparams.c

## Purpose
This file reads EFI boot parameters from the flattened device tree. It extracts the EFI system table address and memory map metadata from either Xen paravirtual UEFI nodes or the normal `/chosen` node.

## Important APIs/Data Structures
The public API is `efi_get_fdt_params(struct efi_memory_map_data *mm)`. `dt_params[]` describes supported FDT paths and property names for system table, memory map base, size, descriptor size, and descriptor version. `efi_get_fdt_prop()` reads big-endian 32-bit or 64-bit property values into native variables.

## Control Flow
`efi_get_fdt_params()` exits if no initial FDT exists, then checks each configured node path. For a found node, it reads the system table first and all memory-map properties after that. Missing non-system-table properties are fatal for EFI setup. Xen nodes set the `EFI_PARAVIRT` flag.

## Dependencies
Dependencies include libfdt, OF initial boot params, EFI memory map data structures, unaligned big-endian helpers, and optional Xen configuration.

## Integration Points
`efi-init.c` calls this at the start of `efi_init()`. Successful output feeds `efi_memmap_init_early()` and system-table mapping. The debug option in `efi.c` controls detailed parameter logging.

## Risks
Property sizes can be either 4 or 8 bytes; 32-bit targets saturate values above `U32_MAX`. Missing memory-map properties prevent EFI initialization. Xen and native node names must remain synchronized with EFI stub handoff.

## Test/Build Signals
Build requires `CONFIG_EFI_PARAMS_FROM_FDT`. Runtime signals include debug logs showing UEFI parameters from `/chosen` or `/hypervisor/uefi`, `EFI_PARAVIRT` set for Xen, and graceful `UEFI not found` output when properties are absent.
