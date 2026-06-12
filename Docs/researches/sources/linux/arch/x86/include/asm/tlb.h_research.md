# Research: sources/linux/arch/x86/include/asm/tlb.h

## Purpose
Provides a declaration-heavy architecture header for TLB invalidation state and helpers. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Enums: `addr_stride`
- Functions/helpers surfaced here: `tlb_flush`, `invlpg`, `__invlpgb`, `__invlpgb_all`, `__tlbsync`, `invlpgb_flush_user_nr_nosync`, `invlpgb_flush_single_pcid_nosync`, `invlpgb_flush_all`, `invlpgb_flush_addr_nosync`, `invlpgb_flush_all_nonglobals`
- Notable macros/constants: `_ASM_X86_TLB_H`, `tlb_flush`, `INVLPGB_FLAG_VA`, `INVLPGB_FLAG_PCID`, `INVLPGB_FLAG_ASID`, `INVLPGB_FLAG_INCLUDE_GLOBAL`, `INVLPGB_FLAG_FINAL_ONLY`, `INVLPGB_FLAG_INCLUDE_NESTED`, `INVLPGB_MODE_ALL_NONGLOBALS`

## Control Flow
The header exposes entry points such as `tlb_flush` that other x86 code calls as part of its runtime path. Inline helpers like `tlb_flush`, `invlpg`, `__invlpgb`, `__invlpgb_all`, `__tlbsync` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_TLB_H`, `tlb_flush`, `INVLPGB_FLAG_VA`, `INVLPGB_FLAG_PCID` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm-generic/tlb.h`, `linux/kernel.h`, `vdso/bits.h`, `vdso/page.h`
- Additional ABI markers: `addr_stride`

## Integration Points
- Specializes generic kernel infrastructure by layering x86-specific constants or inline behavior on top of `asm-generic` primitives.
- Acts as the call boundary for implementation units that provide `tlb_flush`.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere tlb.h is included.
- Link/build signal: providers and callers of `tlb_flush` must still agree on prototypes and calling convention.
- Concurrency signal: SMP stress, lockdep, or MM/TLB-heavy workloads are where semantic regressions usually appear.
