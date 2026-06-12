# Research: sources/linux/arch/arm/nwfpe/ARM-gcc.h

## Purpose
This header adapts the imported SoftFloat code to the ARM/GCC environment by defining integer types, 64-bit literal helpers, inlining macros, and optional symbol renaming for libfloat-style builds.

## Important APIs/Data Structures
- Defines foundational types such as `flag`, `uint8`, `int8`, `bits32`, `bits64`, `float64`-related integer carriers, and exact-width signed/unsigned aliases.
- `BITS64` and `LIT64()` describe compiler support for 64-bit arithmetic and literals.
- `INLINE` standardizes the inlining keyword expected by SoftFloat sources.
- Under `__LIBFLOAT__`, many SoftFloat function names are remapped to GCC soft-float runtime names like `__addsf3`, `__divdf3`, or internal alias names.

## Control Flow
- There is no runtime control flow; the file is purely compile-time configuration.
- Preprocessor branches select whether libfloat compatibility renaming is applied.

## Dependencies
- Included indirectly through [`sources/linux/arch/arm/nwfpe/milieu.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/milieu.h) and then by the wider NWFPE/SoftFloat sources.
- Assumes GCC-compatible handling of `long long` literals and inline semantics.

## Integration Points
- Establishes the base integer/boolean ABI expected by the NetWinder FPE’s SoftFloat-derived code.
- Function renaming here affects linkage if the sources are reused as a compiler runtime component.

## Risks
- Type definitions must remain consistent with SoftFloat assumptions; changes can subtly corrupt arithmetic behavior.
- The optional symbol remapping can create link conflicts or missing symbols if enabled inconsistently.
- This file is infrastructure-heavy and easy to overlook during portability changes.

## Test/Build Signals
- Build signal is successful compilation of SoftFloat/NWFPE sources without type or symbol mismatches.
- Runtime confidence comes indirectly from correct floating-point emulation results.
- No local tests are present.

