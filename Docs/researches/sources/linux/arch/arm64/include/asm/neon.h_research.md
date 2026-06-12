# Research: sources/linux/arch/arm64/include/asm/neon.h

## Purpose
Declares the minimal arm64 kernel NEON/FPSIMD usage contract: a feature predicate and the begin/end hooks that bracket kernel ownership of SIMD state.

## Important APIs/Data Structures
The key interfaces are `cpu_has_neon()`, `kernel_neon_begin()`, and `kernel_neon_end()`.

## Control Flow
There is no complex flow here. Callers test `cpu_has_neon()` through the shared FPSIMD capability predicate, then bracket kernel SIMD use by saving current state in `kernel_neon_begin()` and restoring/releasing it in `kernel_neon_end()`.

## Dependencies
Depends on `asm/fpsimd.h` and generic type definitions.

## Integration Points
Used by crypto, media, and low-level optimized routines that need temporary NEON access in kernel context without corrupting task FPSIMD state.

## Risks
Any mismatch between callers and the FPSIMD ownership protocol can leak or corrupt userspace SIMD registers.

## Test/Build Signals
Signals are successful NEON-using kernel code paths and absence of FPSIMD state corruption across kernel NEON sections.
