# Research: sources/llvm-project/libc/src/__support/fixed_point/sqrt.h

## Purpose
Implements fixed-point square root and integer square root helpers using table-based initial approximations and Newton refinement.

## Important APIs/Data Structures
- `internal::SqrtConfig<T>` specializes approximation tables and output/intermediate types.
- `sqrt_core<Config>(x_frac)` computes square root for normalized fractional inputs in `[0.25, 1)`.
- `sqrt(T)`, `isqrt(T)`, and `isqrt_fast(T)` provide fixed-point and integer square-root entry points.

## Control Flow
- All code is guarded by `LIBC_COMPILER_HAS_FIXED_POINT`.
- `sqrt` normalizes the input by leading-zero count, calls `sqrt_core`, then rescales the result.
- `isqrt` and `isqrt_fast` normalize integers to fixed-point fractions, differ in intermediate precision, and rescale to accum outputs.

## Dependencies
- Depends on stdfix macros, libc CPP bit/limits/type_traits, attributes/config/optimization macros, and `fx_rep.h`.
- Approximation constants were generated with Sollya according to source comments.

## Integration Points
- Supports fixed-point math functions and is declared as the `sqrt` header-library target in CMake.
- Relies on `FXRep` metadata for fraction lengths, storage width, extrema, and shifts.

## Risks
- Approximation tables and rescaling math are precision-sensitive; off-by-one shifts cause broad numerical errors.
- Signed fixed-point support is not directly specialized here, so callers must match available config types.
- The TODO notes missing 64-bit unsigned long accum integer-square-root support.

## Test/Build Signals
- Tests should compare exact quarter/zero cases, interval boundaries, max values, and error bounds for accurate and fast integer square roots.
- Builds must be gated on fixed-point compiler support and table literal suffix support.
