# Research: sources/linux/arch/mips/include/asm/atomic.h

## Purpose
Atomic operations that C can't guarantee us.  Useful for

## Important APIs/Data Structures
Functions/macros: ATOMIC_OPS.
Important macros/constants: _ASM_ATOMIC_H, ATOMIC_OPS, ATOMIC_OP, ATOMIC_OP_RETURN, ATOMIC_FETCH_OP, arch_atomic_add_return_relaxed, arch_atomic_sub_return_relaxed, arch_atomic_fetch_add_relaxed, arch_atomic_fetch_sub_relaxed, arch_atomic_fetch_and_relaxed, arch_atomic_fetch_or_relaxed, arch_atomic_fetch_xor_relaxed.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_ATOMIC_H, ATOMIC_OPS, ATOMIC_OP, ATOMIC_OP_RETURN, ATOMIC_FETCH_OP, arch_atomic_add_return_relaxed, arch_atomic_sub_return_relaxed, arch_atomic_fetch_add_relaxed.

## Dependencies
Direct includes: linux/irqflags.h, linux/types.h, asm/asm.h, asm/barrier.h, asm/compiler.h, asm/cpu-features.h, asm/cmpxchg.h, asm/sync.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
