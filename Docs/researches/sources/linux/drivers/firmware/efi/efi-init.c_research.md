# Research: sources/linux/drivers/firmware/efi/efi-init.c

## Purpose
This file performs early EFI initialization for device-tree boot architectures. It reads EFI parameters from the FDT, initializes the EFI memory map and system table, parses config tables, converts EFI memory descriptors into memblock state, and imports primary display information.

## Important APIs/Data Structures
The main public API is `efi_init()`. Key helpers are `uefi_init()`, `efi_to_phys()`, `reserve_regions()`, and `init_primary_display()`. Important data includes `struct efi_memory_map_data`, global `efi` fields, `primary_display_table`, and `sysfb_primary_display`.

## Control Flow
`efi_init()` retrieves FDT EFI parameters, initializes the early EFI memory map, validates descriptor version, maps and checks the EFI system table, records runtime pointers and revision, parses config tables, reserves/adds memory ranges, finds mirrored memory, initializes ESRT and MOK variable tables, reserves the memory map itself, and optionally initializes primary display data.

## Dependencies
The file depends on FDT EFI parameter parsing, early memremap, memblock, OF memory initialization, sysfb, kexec handover handling, EFI config parsing, ESRT/MOK helpers, and architecture-provided EFI hooks.

## Integration Points
It is the architecture-facing bridge from EFI stub handoff to generic EFI subsystem state. It feeds `efi.c` config table data, `esrt.c`, `earlycon.c`, sysfb, and later runtime-service enabling.

## Risks
If the EFI memory map cannot be mapped, boot panics because it is the authoritative memory description for these EFI boots. Memory reservation must respect special-purpose memory, ACPI reclaim, KHO scratch regions, and usable memory capping. Display table import must clear the handoff table and avoid mapping framebuffer memory as normal RAM.

## Test/Build Signals
Build is selected for ARM/ARM64/RISC-V EFI paths through the EFI Makefile. Runtime signals include `EFI v...` logs, config table summaries, correct memblock population, usable sysfb display, and successful fallback when no FDT EFI parameters exist.
