# Research: sources/linux/arch/arm/mm/tlb-v7.S

## Purpose
This file provides ARMv7 TLB range invalidation using ARMv7 barrier semantics and SMP-vs-UP alternatives, including an erratum-aware path for ARM erratum 720789.

## Important APIs/Data Structures
- Exports `v7wbi_flush_user_tlb_range` and `v7wbi_flush_kern_tlb_range`.
- Uses `mmid`/`asid` helpers to build ASID-qualified user MVAs.
- Uses `ALT_SMP` and `ALT_UP` patching macros so the same source emits different CP15 operations for shareable SMP invalidation versus UP invalidation.
- Integrates with `v7wbi_tlb_fns` and its runtime-selected `tlb_flags` in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c).

## Control Flow
- The user path issues `dsb ish`, aligns the range, composes the ASID-qualified MVA, optionally zeroes ASID on the erratum path for SMP, and invalidates one page at a time using either shareable SMP or UP opcodes.
- The kernel path is similar but uses plain page-aligned kernel MVAs without ASID composition.
- Both functions finish with `dsb ish`, and the kernel path also issues `isb`.

## Dependencies
- Depends on ARMv7 assembler support, `<asm/tlbflush.h>`, and `proc-macros.S`.
- Behavior changes with `CONFIG_ARM_ERRATA_720789` and the SMP alternative-patching infrastructure.

## Integration Points
- The central TLB dispatch file installs these functions into `v7wbi_tlb_fns`.
- Generic ARM MM code relies on them for per-range invalidation on ARMv7 processors.

## Risks
- SMP alternative patching and erratum handling are easy to break because the same source serves multiple runtime modes.
- Barrier placement is mandatory for architectural correctness; removing or moving them risks stale translations on multicore systems.
- User invalidation assumes a stable ASID encoding path.

## Test/Build Signals
- Build signal is successful assembly with alternative patch sections and optional errata config.
- Runtime validation is correct invalidation on both UP and SMP ARMv7 systems, especially around context switches and executable mapping changes.
- No local tests exist.

