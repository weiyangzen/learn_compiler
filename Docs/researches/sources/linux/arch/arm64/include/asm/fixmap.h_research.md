# Research: sources/linux/arch/arm64/include/asm/fixmap.h

## Purpose
Defines the arm64 fixed virtual-address slots used for compile-time-known mappings such as the FDT window, early console memory, text poking, early ioremap slots, and a few subsystem-specific mappings.

## Important APIs/Data Structures
- Enums: `fixed_addresses`.
- Functions and entry points: `early_fixmap_init`, `__set_fixmap`.
- Important macros/constants: `_ASM_ARM64_FIXMAP_H`, `TRAMP_VALIAS`, `NR_FIX_BTMAPS`, `FIX_BTMAPS_SLOTS`, `TOTAL_FIX_BTMAPS`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXADDR_TOT_SIZE`, `FIXADDR_TOT_START`, `FIXMAP_PAGE_IO`, ....

## Control Flow
The key flow is not function execution but address allocation policy. The enum reserves permanent and boot-time slots, and helpers hand those slots to early page-table setup and fixmap mapping functions.

## Dependencies
- Direct header dependencies: `<linux/kernel.h>`, `<linux/math.h>`, `<linux/sizes.h>`, `<asm/boot.h>`, `<asm/page.h>`, `<asm/pgtable-prot.h>`, `<asm-generic/fixmap.h>`.
- Configuration gates visible in this file: `CONFIG_ACPI_APEI_GHES`, `CONFIG_ARM_SDE_INTERFACE`, `CONFIG_KVM`, `CONFIG_RELOCATABLE`, `CONFIG_UNMAP_KERNEL_AT_EL0`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Used by early boot memory setup, FDT access, early ioremap, trampoline mapping, KVM VNCR mapping, and APEI paths.

## Risks
Fixmap index drift changes virtual addresses globally. Bugs here can break early boot or text patching before normal allocators exist.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ACPI_APEI_GHES`, `CONFIG_ARM_SDE_INTERFACE`, `CONFIG_KVM`, `CONFIG_RELOCATABLE`, `CONFIG_UNMAP_KERNEL_AT_EL0`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
