# Research: sources/linux/arch/riscv/errata/thead/errata.c

## Purpose
This source implements T-Head specific errata detection and alternative patch application for RISC-V. It decides which workarounds are required for the current CPU and boot stage, then applies instruction replacements or registers vendor-specific cache maintenance hooks.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `errata_probe_mae`, `thead_errata_cache_inv`, `thead_errata_cache_wback`, `thead_errata_cache_wback_inv`, `errata_probe_cmo`, `errata_probe_pmu`, `errata_probe_ghostwrite`, `thead_errata_probe`, `thead_errata_patch_func`.
- Important data shapes include structs `struct riscv_nonstd_cache_ops`, `struct alt_entry`.
- Notable macros/constants: `CSR_TH_SXSTATUS`, `SXSTATUS_MAEE`, `THEAD_INVAL_A0`, `THEAD_CLEAN_A0`, `THEAD_FLUSH_A0`, `THEAD_SYNC_S`, `THEAD_CMO_OP`.

## Control Flow
Control begins in `thead_errata_patch_func`, which computes the active errata mask via `thead_errata_probe`, iterates the alternative entries, filters by vendor and patch id, and then either copies replacement instructions directly during early boot or patches text under `text_mutex` later. The probe logic is decomposed into per-erratum helpers such as `errata_probe_mae`, `errata_probe_cmo`, `errata_probe_pmu`, and `errata_probe_ghostwrite`, each gated by stage, CPU identity fields, and Kconfig state.

## Dependencies
- Direct includes: `linux/bug.h`, `linux/kernel.h`, `linux/memory.h`, `linux/module.h`, `linux/string.h`, `linux/uaccess.h`, `asm/alternative.h`, `asm/bugs.h`, `asm/cacheflush.h`, `asm/cpufeature.h`.

## Integration Points
The file integrates with the RISC-V alternatives framework through `thead_errata_patch_func`, with cache-maintenance registration through `riscv_noncoherent_register_cache_ops`, with the errata catalog in `asm/errata_list.h`, and with vulnerability handling via `ghostwrite_set_vulnerable`.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.
- Alternative patching and text-rewrite paths are sensitive to instruction length, patch metadata, and boot stage ordering.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `errata_probe_mae`, `thead_errata_cache_inv`, `thead_errata_cache_wback`, `thead_errata_cache_wback_inv`, `errata_probe_cmo`, `errata_probe_pmu`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
