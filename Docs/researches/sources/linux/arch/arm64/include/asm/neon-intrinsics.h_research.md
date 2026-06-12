# Research: sources/linux/arch/arm64/include/asm/neon-intrinsics.h

## Purpose
Adapts the userspace-style ARM NEON intrinsic header for kernel use by forcing 64-bit integer typedef compatibility and suppressing known genksyms and clang diagnostic issues.

## Important APIs/Data Structures
Important mechanisms are the `__INT64_TYPE__` and `__UINT64_TYPE__` redefinitions, the conditional include of `<arm_neon.h>`, and the clang diagnostic suppression for incompatible pointer types.

## Control Flow
The file first rewrites the compiler’s builtin 64-bit integer type macros so `gcc-stdint.h`-style definitions inside the NEON header match the kernel’s `u64/s64` expectations. It then skips the expensive intrinsic header entirely under `__GENKSYMS__`, and relaxes a clang diagnostic that otherwise fires on some intrinsic prototypes.

## Dependencies
Depends on the compiler toolchain headers and the external `<arm_neon.h>` intrinsic definitions.

## Integration Points
Used by arm64 kernel code that wants NEON intrinsics rather than handwritten assembly, while remaining compatible with kernel type conventions and symbol-generation tooling.

## Risks
This header relies on preprocessor surgery against compiler-provided macros. Toolchain changes can break the assumptions, producing subtle type mismatches or parse failures only in some compiler/genksyms modes.

## Test/Build Signals
Signals are successful builds with GCC and Clang, clean genksyms runs, and kernel code using NEON intrinsics compiling without type fallout.
