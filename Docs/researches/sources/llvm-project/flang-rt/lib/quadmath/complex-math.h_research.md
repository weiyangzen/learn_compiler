# Research: sources/llvm-project/flang-rt/lib/quadmath/complex-math.h

## Purpose

`complex-math.h` selects backend macros for COMPLEX(16) math operations used by `complex-math.c`.

## Important APIs/Data Structures

It defines `CAbs`, `CAcos`, `CAcosh`, `CAsin`, `CAsinh`, `CAtan`, `CAtanh`, `CCos`, `CCosh`, `CExp`, `CLog`, `CPow`, `CSin`, `CSinh`, `CSqrt`, `CTan`, and `CTanh` macros.

## Control Flow

For `HAS_QUADMATHLIB`, macros map to `quadmath_wrapper.h` functions like `cacosq`. For `HAS_LDBL128`, macros map to C99 long-double complex functions like `cacosl`. The `HAS_LIBMF128` branch is rejected with a preprocessor error.

## Dependencies

It depends on common float128 typedefs, entry-name macros, optional `quadmath_wrapper.h`, and `<complex.h>` for long-double complex functions.

## Integration Points

This header is the backend abstraction layer for all exported complex quadmath runtime entries.

## Risks

Macro aliases expose backend availability directly. The disabled libmf128 path means some platforms that have scalar f128 support still cannot build complex f128 support here.

## Test/Build Signals

Build signals are the correct backend branch being selected and all macro targets being declared. Tests should ensure complex entry points compile and link for both libquadmath and long-double-libm configurations.
