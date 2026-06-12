# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_lib.h

## Purpose
Central soft-float configuration header used by compiler-rt floating-point builtins. It maps the active precision macro to integer representation types, constants, and common helpers without exporting a public runtime interface.

## Important APIs/Data Structures
Defines precision-specific `fp_t`, `rep_t`, `srep_t`, `half_rep_t`, `REP_C`, `significandBits`, CLZ helpers, and `wideMultiply`. It also defines representation constants (`typeWidth`, `exponentBits`, `maxExponent`, `exponentBias`, `implicitBit`, `significandMask`, `signBit`, `absMask`, `infRep`, `qnanRep`), bitcast helpers `toRep`/`fromRep`, normalization and sticky-shift helpers, and internal libm substitutes such as `__compiler_rt_logbX`, `__compiler_rt_scalbnX`, and `__compiler_rt_fmaxX`.

## Control Flow
Preprocessor branches select single, double, or quad precision. Utility functions operate on integer representations: bitcast, normalize denormals, perform wide left/right shifts, compute logb/scalbn/fmax behavior, and adapt quad handling depending on `CRT_HAS_IEEE_TF`, `CRT_LDBL_128BIT`, and related target macros.

## Dependencies
Includes `int_lib.h`, `int_math.h`, `int_types.h`, and standard limits/stdint/stdbool headers. It depends on compiler support for builtins and, for quad, on target availability of 128-bit integers and floating types.

## Integration Points
Included by arithmetic and conversion implementation `.inc` files such as multiply and fix conversions. Its macros and typedefs are the ABI-independent substrate that concrete builtins specialize before exposing symbols.

## Risks
The header is highly configuration-sensitive. Wrong precision macros, target floating-type detection, or endian assumptions can corrupt every including builtin. Quad support has the highest risk because it combines 128-bit integer arithmetic, target long-double ABI, and software wide multiplication.

## Test/Build Signals
Primary build signal is successful compilation across all precision modes selected by CMake. Tests should stress representation round-trips, denormal normalization, wide multiplication, sticky shifts, NaN/Inf constants, quad target variants, and absence of unintended libm dependencies.
