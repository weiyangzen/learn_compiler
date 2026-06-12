# Research: sources/linux/arch/x86/include/asm/atomic.h

## Purpose
Implements the x86 `arch_atomic_*` API for 32-bit atomic counters using inline assembly, compare-exchange helpers, and architecture memory-ordering rules.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_ATOMIC_H`, `arch_atomic_sub_and_test`, `arch_atomic_inc`, `arch_atomic_dec`, `arch_atomic_dec_and_test`, `arch_atomic_inc_and_test`, `arch_atomic_add_negative`, `arch_atomic_add_return`, `arch_atomic_sub_return`, `arch_atomic_fetch_add`, `arch_atomic_fetch_sub`, `arch_atomic_cmpxchg`.

## Control Flow
Most operations are inline wrappers that select lock-prefixed instructions and, when needed, compose return-value helpers from `cmpxchg` and barrier primitives.

## Dependencies
Direct dependencies are `linux/compiler.h`, `linux/types.h`, `asm/alternative.h`, `asm/cmpxchg.h`, `asm/rmwcc.h`, `asm/barrier.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to atomic arithmetic and synchronization primitives.

## Risks
Atomic semantics are correctness-critical. Size assumptions, missing lock prefixes, or barrier mismatches would cause races that are architecture-specific and difficult to reproduce.

## Test/Build Signals
Relevant signals are compile-time coupling to 6 include(s), 17 macro/constant definition(s), header size of about 178 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
