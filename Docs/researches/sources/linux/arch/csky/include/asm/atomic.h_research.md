# Research: sources/linux/arch/csky/include/asm/atomic.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_ATOMIC_H, __atomic_acquire_fence, __atomic_release_fence, ATOMIC_OP, ATOMIC_FETCH_OP, ATOMIC_OP_RETURN. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: arch_atomic_read, arch_atomic_set, arch_atomic_fetch_add_unless, arch_atomic_inc_unless_negative, arch_atomic_dec_unless_positive, arch_atomic_dec_if_positive. Notable macros/constants: __ASM_CSKY_ATOMIC_H, __atomic_acquire_fence, __atomic_release_fence, ATOMIC_OP, ATOMIC_FETCH_OP, ATOMIC_OP_RETURN, ATOMIC_OPS, arch_atomic_fetch_add_relaxed. Direct header dependencies start with: asm-generic/atomic64.h, asm/cmpxchg.h, asm/barrier.h, asm-generic/atomic.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes asm-generic/atomic64.h, asm/cmpxchg.h, asm/barrier.h, asm-generic/atomic.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time. The file relies on memory-ordering or atomic-instruction semantics, so correctness depends on exact barrier placement and CPU feature assumptions.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
