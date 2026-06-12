# Research: sources/linux/arch/csky/include/asm/futex.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_FUTEX_H, __futex_atomic_op. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: arch_futex_atomic_op_inuser, futex_atomic_cmpxchg_inatomic. Notable macros/constants: __ASM_CSKY_FUTEX_H, __futex_atomic_op. Direct header dependencies start with: asm-generic/futex.h, linux/atomic.h, linux/futex.h, linux/uaccess.h, linux/errno.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes asm-generic/futex.h, linux/atomic.h, linux/futex.h, linux/uaccess.h, linux/errno.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time. Fault-recovery paths are explicitly involved, so exception-table or fixup mismatches can turn recoverable probes into fatal traps. The file relies on memory-ordering or atomic-instruction semantics, so correctness depends on exact barrier placement and CPU feature assumptions. User-memory or privilege-boundary handling is visible here, which raises the risk of security-sensitive access-control regressions.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
