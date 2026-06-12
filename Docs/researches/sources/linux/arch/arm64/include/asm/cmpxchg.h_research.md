# Research: sources/linux/arch/arm64/include/asm/cmpxchg.h

## Purpose
Implements the arm64 exchange, compare-exchange, 128-bit compare-exchange, and value-wait primitives with the correct memory-ordering variants.

## Important APIs/Data Structures
- Functions and entry points: `volatile`, `__lse_ll_sc_body`.
- Important macros/constants: `__ASM_CMPXCHG_H`, `__XCHG_CASE`, `__XCHG_GEN`, `__xchg_wrapper`, `arch_xchg_relaxed`, `arch_xchg_acquire`, `arch_xchg_release`, `arch_xchg`, `__CMPXCHG_CASE`, `__CMPXCHG128`, ....

## Control Flow
Macro-generated helpers dispatch by operand size and ordering. Exchange paths emit either LL/SC loops or LSE atomics through alternatives; compare-exchange paths share the same split; wait helpers loop with `wfe` until the observed value no longer matches the expected one.

## Dependencies
- Direct header dependencies: `<linux/build_bug.h>`, `<linux/compiler.h>`, `<asm/barrier.h>`, `<asm/lse.h>`.

## Integration Points
Forms the architecture backend for generic `arch_xchg*`, `arch_cmpxchg*`, and synchronization code throughout the kernel.

## Risks
This header encodes core atomic semantics. Incorrect barriers, wrong fallback selection, or broken 128-bit assumptions would destabilize locks, refcounts, and RCU-adjacent code globally.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
