# Research: sources/llvm-project/flang-rt/lib/quadmath/math-entries.h

## Purpose

`math-entries.h` defines the backend abstraction for scalar REAL(16) math wrappers. It provides fallback caller templates and specializations that map Flang runtime names to libquadmath or long-double libm functions.

## Important APIs/Data Structures

`DEFINE_FALLBACK`, `DEFINE_SIMPLE_ALIAS`, fallback structs such as `Acos`, `Sin`, `Ilogb`, `Qnan`, `Nextafter`, and macros `F128_RT_INFINITY`/`F128_RT_QNAN` are central.

## Control Flow

The header first defines crash-on-use fallback templates for every required operation. Backend branches then specialize the same caller names with aliases to `*q` libquadmath functions or standard/long-double libm functions. Entry `.cpp` files call `Caller<true>::invoke(...)`.

## Dependencies

It depends on `terminator.h`, `tools.h`, common float128 support, entry-name macros, `<cmath>`, `<cfloat>`, type traits, `quadmath_wrapper.h` for libquadmath, and optional libm/GNU Bessel functions.

## Integration Points

Every scalar quadmath wrapper includes this header, and `numeric-template-specs.h` uses it to specialize generic numeric templates for REAL(16).

## Risks

Unsupported backend functions fail only when invoked, via fallback crash. The `HAS_LIBMF128` path is explicitly unsupported. Bessel functions under long-double libm are only aliased for glibc with `_GNU_SOURCE`.

## Test/Build Signals

Build signals are backend macro selection and successful static assertions for aliases. Tests should verify each caller exists in configured backends and that unsupported entries fail with the intended diagnostic.
