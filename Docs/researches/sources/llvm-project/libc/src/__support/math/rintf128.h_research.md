# Research: sources/llvm-project/libc/src/__support/math/rintf128.h

## Purpose
`sources/llvm-project/libc/src/__support/math/rintf128.h` provides the inline `rintf128(float128 x)` adapter for the `rint` family. Its job is to expose libc's type-specific entry point while delegating the actual nearest-integer operation to FPUtil or to an allowed compiler builtin.

## Important APIs/Data Structures
The public API is `LIBC_INLINE`/`LIBC_CONSTEXPR` `float128 rintf128(float128 x)`. The important delegated operation is `fputil::round_using_current_rounding_mode`, which implements current floating-point rounding mode and raises inexact as the FPUtil helper defines. No local data structures or tables are defined. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is available via the float128 type header.

## Control Flow
The wrapper chooses a compiler builtin when the file's preprocessor checks allow it outside constexpr mode; otherwise it calls the FPUtil helper. The return value is the rounded `float128` value with special cases handled by the delegated helper or builtin.

## Dependencies
The core dependency is `src/__support/FPUtil/NearestIntegerOperations.h` plus `src/__support/macros/config.h`. bfloat16 and optional float16/float128 variants include their type support headers; some float16 paths also include cast and CPU-feature macros.

## Integration Points
This header backs the public `rintf128` math symbol and keeps the rounding family consistent with other type variants. It is also a compile-time policy point where builtin use is selected without changing callers.

## Risks
The main risks are incorrect macro selection, loss of constexpr compatibility, or divergence between builtin and FPUtil semantics for exceptions and rounding modes. The `float16` variants may cast through `float` or use builtins when target macros permit; `float`, `double`, and other variants have builtin fast paths when the corresponding `__LIBC_USE_BUILTIN_*` macro is active and constexpr mode is not requested.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should include halfway values, already-integral values, signed zeros, infinities, NaNs, and active rounding-mode cases where the operation observes the current mode.
