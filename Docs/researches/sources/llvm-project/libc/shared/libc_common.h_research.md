# Research: sources/llvm-project/libc/shared/libc_common.h

## Purpose
`sources/llvm-project/libc/shared/libc_common.h` centralizes configuration defaults needed when LLVM libc shared headers are consumed from other LLVM projects. It fixes errno, fenv, and namespace defaults before shared math wrappers include implementation code.

## Important APIs/Data Structures
Important macros are `LIBC_ERRNO_MODE`, `LIBC_ERRNO_MODE_SYSTEM_INLINE`, `LIBC_MATH_USE_SYSTEM_FENV`, and `LIBC_NAMESPACE`. The header also enforces that a preexisting `LIBC_ERRNO_MODE` must already be `LIBC_ERRNO_MODE_SYSTEM_INLINE`.

## Control Flow
Preprocessor checks validate or define `LIBC_ERRNO_MODE`, define `LIBC_MATH_USE_SYSTEM_FENV` when absent, and default `LIBC_NAMESPACE` to `__llvm_libc`. The `#error` path stops builds configured with an incompatible errno mode.

## Dependencies
The file has no include dependencies in the listed source; it depends on build configuration macros being provided consistently by consumers.

## Integration Points
Shared math headers include this file before forwarding names from `src/__support/math`, making the shared interface use system errno/fenv behavior and a stable namespace default.

## Risks
The hard `#error` is intentional but can break consumers that include shared headers after setting a different errno mode. Namespace defaults also matter because wrappers refer to `LIBC_NAMESPACE_DECL` from the broader libc configuration.

## Test/Build Signals
Build signals are successful inclusion in shared wrapper headers under system-inline errno mode. Test signals include consumers compiling with default settings and failing clearly when an incompatible errno mode is injected.
