# Research: sources/llvm-project/flang/include/flang/Evaluate/pgmath.h.inc

## Purpose
This include file defines the macro-driven libpgmath interface used for intrinsic folding and code generation introspection. It can declare runtime functions or visit selected function symbols by type and implementation flavor.

## Important APIs/data structures
Control macros include `PGMATH_DECLARE`, `PGMATH_USE_S`, `PGMATH_USE_D`, `PGMATH_USE_C`, `PGMATH_USE_Z`, `PGMATH_USE_OTHER`, `PGMATH_USE_ALL_TYPES`, and selectors `PGMATH_FAST`, `PGMATH_PRECISE`, and `PGMATH_RELAXED`.

The file conditionally defines C complex ABI marker types `c_float_complex_t` and `c_double_complex_t`. Macro families generate real, complex, all-floating, binary-real, and binary-complex declarations for fast, relaxed, and precise implementations.

Declared intrinsic families include trigonometric, hyperbolic, inverse, bessel, error, gamma, hypot, log, mod, pow, sqrt, and integer power variants.

## Control flow
Users define macros before including the file. The include expands declarations and visitor callbacks in intrinsic alphabetical order, then undefines its control macros. `PGMATH_DECLARE` mode enables extern C declarations and all implementation flavors.

## Dependencies
This file is self-contained macro text but assumes C/C++ ABI types, optional `_Complex` availability, Windows complex names when relevant, and `int64_t` availability in the inclusion context.

## Integration points
Intrinsic runtime wrapper generation and codegen can include this file multiple times with different macro definitions to declare, enumerate, or map libpgmath functions.

## Risks
The file is highly macro-sensitive. ABI distinction between C `_Complex` and C++ `std::complex` is explicitly risky. There are apparent macro-name inconsistencies such as `PGMATH_ALL_FP_IMPL` referencing `PGMATH_FAST_COMPLEX_IMPL` and `PGMATH_DELCARE_POW` spelling, so build coverage around every inclusion mode is important.

## Test/build signals
Build tests should include declaration mode, visitor mode, all type-specific visitors, each implementation flavor, Windows and non-Windows complex definitions, and linking vs non-linking marker behavior.
