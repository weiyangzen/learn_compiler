# Research: sources/linux/drivers/firmware/efi/arm-runtime.c

## Purpose
This file enables EFI runtime services on ARM and ARM64 after early boot by building the dedicated EFI runtime page table, remapping EFI memory maps late, applying memory permissions, and installing runtime service callbacks.

## Important APIs/Data Structures
Key APIs are `efi_virtmap_load()`, `efi_virtmap_unload()`, and the init functions `arm_enable_runtime_services()` and `arm_dmi_init()`. Important state is the global `efi_mm` address space, EFI memory descriptors with `EFI_MEMORY_RUNTIME`, and optional `ptdump_info` exposing EFI page tables in debugfs.

## Control Flow
`early_initcall(arm_enable_runtime_services)` checks EFI boot state, remaps the EFI memory map with `efi_memmap_init_late()`, inserts soft-reserved resources if requested, honors `efi_runtime_disabled()`, builds runtime mappings through `efi_virtmap_init()`, calls `efi_native_runtime_setup()`, and sets `EFI_RUNTIME_SERVICES`. `core_initcall(arm_dmi_init)` runs `dmi_setup()` early enough for ARM DMI consumers.

## Dependencies
The file depends on architecture EFI mapping helpers, page-table allocation, memblock, resource insertion, EFI memory attribute permission application, DMI, and optional page-table dump support.

## Integration Points
Generic EFI runtime wrappers call `efi_virtmap_load()` and `efi_virtmap_unload()` around firmware calls. DMI setup connects ARM EFI boots to generic DMI matching. Soft-reserved EFI memory appears in the global I/O memory resource tree.

## Risks
Runtime mappings must exist for every runtime descriptor and must respect firmware-provided virtual addresses. Failures disable runtime services. Soft-reserve resource insertion can fail under memory pressure. Switching page tables requires preemption control.

## Test/Build Signals
Build coverage comes from ARM/ARM64 EFI configurations. Runtime signals include log messages about remapping EFI services, debugfs page tables when enabled, successful EFI variable/runtime calls, and DMI availability on ARM EFI systems.
