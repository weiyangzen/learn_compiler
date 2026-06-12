# Research: sources/linux/arch/loongarch/kernel/fpu.S

## Purpose
Implements low-level save/restore and initialization assembly for LoongArch FPU, LSX, and LASX register state.

## Important APIs/Data Structures
Assembly labels/macros: `EX`, `sc_save_fp`, `sc_restore_fp`, `sc_save_fcc`, `sc_restore_fcc`, `sc_save_fcsr`, `sc_restore_fcsr`, `sc_save_lsx`, `sc_restore_lsx`, `sc_save_lasx`. Exported symbols: `_save_fp`, `_save_lsx`, `_restore_lsx_upper`, `_save_lasx`, `_restore_lasx_upper`, `_save_fp_context`, `_restore_fp_context`, `_save_lsx_context`.

## Control Flow
Primary assembly entry labels are `EX`, `sc_save_fp`, `sc_restore_fp`, `sc_save_fcc`, `sc_restore_fcc`, `sc_save_fcsr`, `sc_restore_fcsr`, `sc_save_lsx`. Control flow is a set of leaf save/restore/clear routines for FP and vector state, chosen by higher-level C code based on enabled extension bits. Conditional assembly paths are gated by `CONFIG_32BIT`, `CONFIG_CPU_HAS_LBT`, `CONFIG_CPU_HAS_LSX`, `CONFIG_CPU_HAS_LASX`.

## Dependencies
Direct dependencies visible in this file include `linux/export.h`, `asm/asm.h`, `asm/asmmacro.h`, `asm/asm-extable.h`, `asm/asm-offsets.h`, `asm/errno.h`, `asm/fpregdef.h`, `asm/loongarch.h`, `asm/regdef.h`, `asm/unwind_hints.h`. Important configuration gates are `CONFIG_32BIT`, `CONFIG_CPU_HAS_LBT`, `CONFIG_CPU_HAS_LSX`, `CONFIG_CPU_HAS_LASX`. Assembly dependencies are particularly sensitive to matching offsets/macros from architecture headers such as register definitions, CSR bit encodings, and stack-frame layout macros.

## Integration Points
Integration is explicit through exported symbols `_save_fp`, `_save_lsx`, `_restore_lsx_upper`, `_save_lasx`, `_restore_lasx_upper`, `_save_fp_context`, `_restore_fp_context`, `_save_lsx_context`, which other kernel units can bind to directly. Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`, `CONFIG_CPU_HAS_LBT`, `CONFIG_CPU_HAS_LSX`, `CONFIG_CPU_HAS_LASX`.

## Test/Build Signals
Build confidence comes from successful assembly plus boot/exception smoke tests, because many failures only surface when the CPU actually enters the corresponding vector or save/restore path.
