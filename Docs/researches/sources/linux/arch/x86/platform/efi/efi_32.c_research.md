# Research: sources/linux/arch/x86/platform/efi/efi_32.c

## Purpose
`efi_32.c` contains the 32-bit x86 implementation of EFI runtime-memory mapping and the handoff into EFI virtual mode.

## Important APIs/data structures
- `efi_map_region()`: maps runtime descriptors through direct mapping or `ioremap_cache()`.
- `efi_set_virtual_address_map()`: enters the special page tables, disables interrupts, and invokes `efi_call_svam`.
- `efi_runtime_update_mappings()`: marks runtime code executable after relocation on NX systems.
- `arch_efi_call_virt_setup()` / `arch_efi_call_virt_teardown()`: runtime-call prologue/epilogue.

## Control flow
Runtime descriptors are mapped either by reusing existing linear mappings or by creating cached IO mappings. Virtual-mode entry switches CR3 to `initial_page_table`, swaps the GDT, disables interrupts, calls the assembly stub to run `SetVirtualAddressMap()`, and then restores the previous address-space and GDT state.

## Dependencies
It depends on x86 paging/GDT helpers, the `efi_call_svam` assembly stub, EFI descriptor iteration, and page-attribute helpers like `set_memory_uc()` and `set_memory_x()`.

## Integration points
This file is the 32-bit architecture backend used by common EFI code in `efi.c`.

## Risks
The virtual-mode transition path is low-level and hard to recover from if broken. It also deliberately exposes runtime code as executable on NX-capable systems after relocation.

## Test/build signals
Runtime signals are successful EFI virtual-mode entry and functioning runtime services. Optional page-table dumps are available behind `CONFIG_EFI_PGT_DUMP`.
