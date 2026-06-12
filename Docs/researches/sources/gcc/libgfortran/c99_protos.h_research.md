# Research: sources/gcc/libgfortran/c99_protos.h

## Purpose
`c99_protos.h` is a compatibility header that declares C99 and C99-adjacent math functions when the target headers or libc do not expose them cleanly. It lets libgfortran call a broad set of scalar and complex math APIs through a uniform surface controlled by `configure` results.

## Important APIs/data structures
- A dense set of `HAVE_*` feature guards for real, long-double, and complex entry points.
- Prototype declarations for functions such as `acosf`, `roundl`, `nextafterf`, `j0f`, `erff`, `clogl`, `cpowl`, `csqrtl`, and many others.
- Fallback enablement tied to builtin availability, for example `HAVE_INLINE_BUILTIN_COPYSIGN` and `HAVE_INLINE_BUILTIN_FABS`.

## Control flow
There is no runtime control flow. Preprocessor conditions decide whether each prototype should be declared and, in some cases, whether a corresponding `HAVE_*` macro should be synthesized. Many long-double and complex declarations depend on a supporting subset of real-valued primitives, reflecting how libgfortran can emulate higher-level operations if lower-level pieces exist.

## Dependencies
- `configure` output in `config.h`, especially the feature macros produced from `acinclude.m4`.
- C99 complex support and compiler acceptance of `float complex`, `double complex`, and `long double complex`.
- Target libc/libm symbol availability.

## Integration points
This header is a bridge between configure-time feature detection and libgfortran source files implementing Fortran intrinsics. It prevents missing prototypes, reduces implicit-declaration hazards, and documents which math entry points the runtime expects to use or emulate.

## Risks
- Declaring a function does not guarantee the final link succeeds if configure mis-detects the symbol.
- The header may mask platform-header defects, but it cannot fix ABI mismatches.
- Complex fallback coverage is broad; small changes in `HAVE_*` macros can alter which code paths build.

## Test/build signals
- Compiler warnings about conflicting declarations or missing complex support are immediate signals.
- Link failures against `libm` or `libquadmath` indicate a bad probe/header combination.
- Intrinsic math tests are the best downstream validation because this file’s correctness is mostly integration-driven.
