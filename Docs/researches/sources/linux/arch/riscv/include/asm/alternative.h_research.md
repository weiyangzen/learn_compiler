# Research: sources/linux/arch/riscv/include/asm/alternative.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `apply_boot_alternatives`, `apply_early_boot_alternatives`, `apply_module_alternatives`, `riscv_alternative_fix_offsets`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `apply_boot_alternatives`, `apply_early_boot_alternatives`, `apply_module_alternatives`, `riscv_alternative_fix_offsets`, `andes_errata_patch_func`, `mips_errata_patch_func`, `sifive_errata_patch_func`, `thead_errata_patch_func`, `riscv_cpufeature_patch_func`.
- Important data shapes include structs `struct alt_entry`.
- Notable macros/constants: `__ASM_ALTERNATIVE_H`, `PATCH_ID_CPUFEATURE_ID`, `PATCH_ID_CPUFEATURE_VALUE`, `RISCV_ALTERNATIVES_BOOT`, `RISCV_ALTERNATIVES_MODULE`, `RISCV_ALTERNATIVES_EARLY_BOOT`, `__ALT_PTR`, `ALT_OLD_PTR`, `ALT_ALT_PTR`.

## Control Flow
This file exposes behavior through helpers such as `apply_boot_alternatives`, `apply_early_boot_alternatives`, `apply_module_alternatives`, `riscv_alternative_fix_offsets`, `andes_errata_patch_func`, `mips_errata_patch_func`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_ALTERNATIVE_H, ifndef  __ASSEMBLER__, ifdef  CONFIG_RISCV_ALTERNATIVE.

## Dependencies
- Direct includes: `asm/alternative-macros.h`, `linux/init.h`, `linux/kernel.h`, `linux/types.h`, `linux/stddef.h`, `asm/hwcap.h`.
- Important build-time gates: `CONFIG_RISCV_ALTERNATIVE`.

## Integration Points
Integration happens through callers of `apply_boot_alternatives`, `apply_early_boot_alternatives`, `apply_module_alternatives`, `riscv_alternative_fix_offsets`, `andes_errata_patch_func`; neighbor headers such as `asm/alternative-macros.h`, `linux/init.h`, `linux/kernel.h`, `linux/types.h`, `linux/stddef.h`; type contracts like `struct alt_entry`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- Alternative patching and text-rewrite paths are sensitive to instruction length, patch metadata, and boot stage ordering.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ALTERNATIVE`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `apply_boot_alternatives`, `apply_early_boot_alternatives`, `apply_module_alternatives`, `riscv_alternative_fix_offsets`, `andes_errata_patch_func`, `mips_errata_patch_func`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
