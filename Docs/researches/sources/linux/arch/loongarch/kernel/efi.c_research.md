# Research: sources/linux/arch/loongarch/kernel/efi.c

## Purpose
Implements LoongArch EFI runtime setup, system table parsing, memory-map reservation, and firmware framebuffer handoff.

## Important APIs/Data Structures
Key types: `sysfb_display_info`, `efi_boot_memmap`, `efi_memory_map_data`. Key entry points: `early_memremap_ro`, `efi_native_runtime_setup`, `set_bit`, `__section`, `early_memunmap`, `efi_systab_report_header`, `efi_config_parse_tables`, `init_primary_display`, `panic`, `memblock_reserve`. Exported symbols: `sysfb_primary_display`.

## Control Flow
Main functions in this unit include `early_memremap_ro`, `efi_native_runtime_setup`, `set_bit`, `__section`, `early_memunmap`, `efi_systab_report_header`, `efi_config_parse_tables`, `init_primary_display`, `panic`, `memblock_reserve`. The EFI path maps firmware tables read-only where possible, validates and reports the system table, records memory-map data, reserves regions in memblock, and optionally exposes firmware framebuffer information to sysfb. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_SYSFB`, `CONFIG_EFI_EARLYCON`, `CONFIG_64BIT`.

## Dependencies
Direct dependencies visible in this file include `linux/acpi.h`, `linux/efi.h`, `linux/efi-bgrt.h`, `linux/init.h`, `linux/kernel.h`, `linux/export.h`, `linux/io.h`, `linux/kobject.h`, `linux/memblock.h`, `linux/reboot.h`. Important configuration gates are `CONFIG_SYSFB`, `CONFIG_EFI_EARLYCON`, `CONFIG_64BIT`.

## Integration Points
Integration is explicit through exported symbols `sysfb_primary_display`, which other kernel units can bind to directly. It integrates firmware-discovered platform data into later generic subsystems such as memblock, irqchip, topology, serial/console, sysfb, and NUMA handling.

## Risks
Firmware-provided tables are only as trustworthy as the platform, so parser assumptions and fallback behavior must tolerate malformed or partial inputs. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_SYSFB`, `CONFIG_EFI_EARLYCON`, `CONFIG_64BIT`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
