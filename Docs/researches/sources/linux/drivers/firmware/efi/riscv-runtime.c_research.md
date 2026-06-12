# Research: sources/linux/drivers/firmware/efi/riscv-runtime.c

## Purpose

This file enables EFI Runtime Services on RISC-V after early boot. It remaps the EFI memory map, creates an EFI runtime page table, applies memory-attribute permissions, switches address spaces around firmware calls, and initializes DMI through EFI.

## Important APIs/Data Structures

- `efi_virtmap_init()` allocates `efi_mm.pgd`, initializes context state, maps every `EFI_MEMORY_RUNTIME` descriptor, rejects missing virtual maps (`U64_MAX`), and applies memory attributes.
- `riscv_enable_runtime_services()` performs early runtime enablement and soft-reserve resource insertion.
- `arch_efi_call_virt_setup()` syncs kernel mappings and switches to `efi_mm`.
- `arch_efi_call_virt_teardown()` switches back and reenables preemption.
- `riscv_dmi_init()` calls `dmi_setup()` at core init.

## Control Flow

The early initcall returns if EFI boot is absent, unmaps the early memory map, remaps it late, inserts soft-reserved resources when policy is enabled, honors `efi_runtime_disabled()`, skips setup for paravirtual runtime services, builds the runtime page table, installs native runtime wrappers, and sets `EFI_RUNTIME_SERVICES`. Runtime calls later switch to `efi_mm` for the duration of each firmware call.

## Dependencies

It depends on RISC-V page table and MMU helpers, EFI memory-map helpers, `efi_create_mapping()`, memory-attributes permission setter, runtime wrapper setup, DMI, resource management, and preemption/MM switching APIs.

## Integration Points

`runtime-wrappers.c` calls the arch setup/teardown hooks around each runtime service. EFI memory descriptors populated by the stub's `SetVirtualAddressMap()` determine mappings. DMI setup depends on EFI-provided SMBIOS data on RISC-V.

## Risks

If the stub did not install virtual addresses, runtime services are disabled. Page-table synchronization and MM switching must be correct on every CPU executing runtime calls. Soft-reserve resource insertion allocates memory during early init and may stop early on allocation failure.

## Test/Build Signals

Build signals include RISC-V EFI runtime configurations. Runtime signals include `Remapping and enabling EFI services`, working EFI variables/time/capsule calls, DMI data availability, and clean fallback logs when runtime services are disabled or mappings are invalid.
