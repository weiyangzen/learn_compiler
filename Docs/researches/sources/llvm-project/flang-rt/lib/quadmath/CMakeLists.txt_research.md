# Research: sources/llvm-project/flang-rt/lib/quadmath/CMakeLists.txt

## Purpose

`lib/quadmath/CMakeLists.txt` configures Flang's REAL(16)/COMPLEX(16) math runtime support and selects whether sources build as a standalone static library or feed into the main runtime.

## Important APIs/Data Structures

It defines the `sources` list, `FortranFloat128MathILib` interface library, checks `FLANG_RUNTIME_F128_MATH_LIB`, `FLANG_INCLUDE_QUADMATH_H`, `HAVE_LDBL_MANT_DIG_113`, libm probes, and conditionally creates `flang_rt.quadmath`.

## Control Flow

If `libquadmath` is requested, it requires `quadmath.h` and either builds a static `flang_rt.quadmath` on non-Windows or contributes sources/definitions through the interface target on Windows. If long double has 113 mantissa bits, it uses libm and adds sources to the interface. A potential `sinf128` path is detected but not enabled.

## Dependencies

It depends on CMake library/header checks, runtime build variables, `add_flangrt_library`, libquadmath or libm availability, and the wrapper sources in this directory.

## Integration Points

The runtime CMake imports `FortranFloat128MathILib` interface sources and definitions when REAL(16) math should be compiled into `flang_rt.runtime`; otherwise non-Windows builds link the separate `flang_rt.quadmath` library.

## Risks

The supported backend matrix is narrow; unsupported third-party libraries and missing `quadmath.h` are fatal. The `HAS_LIBMF128` path is intentionally disabled. Windows avoids a separate library, so compile definitions must propagate correctly.

## Test/Build Signals

Build signals are CMake selecting the intended backend, definitions such as `HAS_QUADMATHLIB`/`HAS_LIBM`, and successful compilation/linkage of REAL(16) entries.
