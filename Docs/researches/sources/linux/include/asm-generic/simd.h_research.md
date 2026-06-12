# Research: sources/linux/include/asm-generic/simd.h

## Purpose
Defines generic SIMD context-use helpers and default availability policy.

## Important APIs/Data Structures
- Inline functions: `may_use_simd`.

## Control Flow
Callers enter through the inline helpers (`may_use_simd()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: `<linux/compiler_attributes.h>`, `<linux/preempt.h>`, `<linux/sched.h>`, `<linux/types.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
