# Research: sources/linux/arch/arm64/include/uapi/asm/sve_context.h

## Purpose
- Provides low-level SVE sizing and offset macros that other ARM64 UAPI headers build on.

## Important APIs/data structures
- Defines vector-length bounds such as `__SVE_VQ_MIN`, `__SVE_VQ_MAX`, `__SVE_VL_MIN`, and `__SVE_VL_MAX`.
- Exports helper macros for validating vector length and computing Z-register, predicate-register, and FFR sizes and offsets.

## Control flow
- There is no runtime flow; higher-level UAPI headers call these macros while defining ptrace and signal-frame layouts.

## Dependencies
- Depends only on Linux integer types.

## Integration points
- Shared foundation for the larger `ptrace.h` and `sigcontext.h` UAPI layouts.

## Risks
- Even though this file is small, mistakes propagate broadly because many other ABI size formulas are thin wrappers over these macros.

## Test/build signals
- Build signal is successful compilation of ptrace, signal, and KVM UAPI that reuse these definitions.
