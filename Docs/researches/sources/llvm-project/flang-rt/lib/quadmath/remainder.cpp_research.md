# Research: sources/llvm-project/flang-rt/lib/quadmath/remainder.cpp

## Purpose

`sources/llvm-project/flang-rt/lib/quadmath/remainder.cpp` exposes the Fortran/runtime REAL(16) remainder entry. It is a thin ABI wrapper that lets lowered Flang code call the selected 128-bit floating-point math implementation through the runtime entry-name scheme.

## Important APIs/Data Structures

The central API is `RemainderF128` with signature `REAL(16), REAL(16) -> REAL(16)`. It returns a REAL(16) IEEE-style remainder result and delegates to `Remainder<true>::invoke(...)` from `math-entries.h`.

## Control Flow

The file includes `math-entries.h`, opens the `Fortran::runtime` C ABI block, conditionally emits the entry when `HAS_LDBL128 || HAS_FLOAT128`, and immediately forwards its arguments to the configured math caller.

## Dependencies

`math-entries.h` supplies `CppTypeFor`, `TypeCategory`, `RTDEF`, fallback caller templates, and aliases to either libquadmath or long-double libm routines. The build path is selected by `lib/quadmath/CMakeLists.txt`.

## Integration Points

This entry is linked into `flang_rt.quadmath` or into `flang_rt.runtime` through `FortranFloat128MathILib` so compiler lowering can use a stable runtime symbol for REAL(16) math.

## Risks

The wrapper has no local validation; domain handling, NaNs, infinities, errno/exception behavior, and availability all come from the selected third-party math backend. If no backend specializes the caller, the fallback crashes at runtime.

## Test/Build Signals

Build signals are successful conditional compilation with `HAS_LDBL128` or `HAS_FLOAT128` and symbol export under the expected `RTDEF` name. Test signals are REAL(16) intrinsic results matching the backend across ordinary, boundary, NaN, and infinity inputs.
