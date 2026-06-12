# Research: sources/linux/arch/arm64/include/asm/simd.h

## Purpose
This header controls whether kernel code may use arm64 SIMD/FPSIMD state and provides scoped guard helpers for borrowing NEON state safely.

## Important APIs/data structures
The main API is `may_use_simd()`. It also defines a lock-guard type through `DEFINE_LOCK_GUARD_1(ksimd, ...)` and the convenience scope macros `__scoped_ksimd()` and `scoped_ksimd()`.

## Control flow
When `CONFIG_KERNEL_MODE_NEON` is enabled, `may_use_simd()` checks that system capabilities are finalized, FPSIMD is supported, and execution is not in hardirq or NMI context. Without kernel-mode NEON support, it always returns false. The scoped guard macros wrap `kernel_neon_begin()` / `kernel_neon_end()` so callers can borrow SIMD state with structured cleanup semantics.

## Dependencies
It depends on `asm/neon.h` for the actual save/restore entry points and on IRQ, preemption, and percpu infrastructure from Linux headers.

## Integration points
Cryptography, optimized memory routines, and any other kernel code that wants to use SIMD register state in non-user context use these helpers. The guard integrates with task FPSIMD ownership stored in `thread_struct`.

## Risks
Improper use in interrupt/NMI context or before feature finalization would corrupt SIMD state. The guard macros assume callers understand the scope semantics and lifetime of the temporary state buffer.

## Test/build signals
Coverage depends on `CONFIG_KERNEL_MODE_NEON`. Runtime validation comes from stable kernel SIMD users, absence of FPSIMD corruption across context switches, and correct warnings if `may_use_simd()` is queried before capabilities finalize.
