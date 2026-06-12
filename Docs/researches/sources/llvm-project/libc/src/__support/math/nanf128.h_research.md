# Research: sources/llvm-project/libc/src/__support/math/nanf128.h

## Purpose
Provides `nanf128` for constructing a quiet NaN of type `float128` from a string payload argument. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr float128 nanf128(const char *arg)`; calls `internal::strtonan<float128>(arg)`, copies any parse error into `libc_errno`, and returns `result.value`. There are no local tables or custom structures in this header.

## Control flow
The only local branch checks `result.has_error()` before assigning `libc_errno`; payload parsing and NaN construction happen in `str_to_float.h`.

## Dependencies
`src/__support/str_to_float.h` supplies `internal::strtonan`; `libc_errno.h` exposes the errno storage; optional type gates cover float16/float128 and bfloat16.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Payload grammar, truncation, and errno semantics are outside this wrapper. Because it is marked `constexpr` but may write `libc_errno` at runtime, build modes should ensure that path remains valid for intended use.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
