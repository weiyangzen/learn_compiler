# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/adddf3.S

## Purpose
Implements ARM/Thumb2 double-precision software add, subtract, and reversed subtract with IEEE round-to-nearest-even.

## Important APIs/Data Structures
Exports `__adddf3`, `__aeabi_dadd`, `__aeabi_drsub`, `__subdf3`, and `__aeabi_dsub`; uses register aliases from `crt_endian.h`.

## Control Flow
Fast paths classify uncommon operands, route equal-sign operations to magnitude addition and opposite-sign operations to magnitude subtraction, normalize mantissas, align exponents, round, and branch to special handlers for zero, denormal, infinity, and NaN.

## Dependencies
Includes `../assembly.h` and `crt_endian.h`; supports both soft-float and VFP calling conventions.

## Integration Points
Supplies ARM EABI double arithmetic helpers and libgcc-compatible symbols.

## Risks
Very dense hand-written FP control flow; NaN propagation, signed zero, denormal normalization, and rounding carries are subtle.

## Test/Build Signals
Needs exhaustive FP edge tests plus ARM/Thumb and hard/soft-float ABI builds.
