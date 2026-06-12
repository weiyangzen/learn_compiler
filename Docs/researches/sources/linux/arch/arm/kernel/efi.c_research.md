# Research: sources/linux/arch/arm/kernel/efi.c

## Purpose
Provides ARM-specific EFI memory mapping and firmware-state validation during EFI boot.

## Important APIs/Data Structures
Defines `efi_set_mapping_permissions()`, `efi_create_mapping()`, `arm_efi_init()`, internal `set_permissions()`, and `load_cpu_state_table()`. Uses `efi_memory_desc_t`, `map_desc`, `efi_arch_tables`, and `struct efi_arm_entry_state`.

## Control Flow
`efi_create_mapping()` selects a memory type from EFI attributes and calls `create_mapping_late()`, then optionally tightens page permissions through `efi_set_mapping_permissions()`. `arm_efi_init()` runs generic `efi_init()`, drops early memmap mappings, and inspects the optional CPU-state config table to warn if firmware entered or exited boot services with MMU/DCACHE disabled.

## Dependencies
Depends on generic EFI core, ARM MMU mapping helpers, early remap APIs, page table mutation via `apply_to_page_range()`, and EFI attribute constants.

## Integration Points
Connects EFI memory descriptors to ARM page-table setup and exposes ARM-specific firmware diagnostics through `efi_arch_tables`.

## Risks
Incorrect attribute translation can weaken permissions or map memory with the wrong cacheability. The permission pass deliberately skips section-mapped regions, so its assumptions about granularity matter.

## Test/Build Signals
Boot logs show firmware-state warnings and optional debug dumps. Successful EFI boots with correct runtime mappings are the main integration signal.
