# Research: sources/llvm-project/compiler-rt/lib/builtins/extendhfsf2.c

## Purpose
Implements floating-point widening conversion `__extendhfsf2` from half precision to single precision. It also exposes `__gnu_h2f_ieee`, `__aeabi_h2f` when the target ABI requires them.

## Important APIs/Data Structures
Exports `__extendhfsf2` with `COMPILER_RT_ABI`. The file defines source/destination precision macros such as those visible in the source and includes `fp_extend_impl.inc`; some quad conversions include `fp_lib.h` first to select quad support.

## Control Flow
The shared extend implementation decodes source sign, exponent, and significand, handles zero/denormal/infinity/NaN cases, rebiases the exponent for the wider destination, shifts the significand into the destination layout, and preserves NaN payload/sign where supported.

## Dependencies
Depends on listed shared floating-point extension infrastructure through `fp_extend_impl.inc` and, for quad or extended cases, `fp_lib.h`/`int_lib.h` as included by the file.

## Integration Points
Used by soft-float conversion lowering and ABI compatibility symbols for half/single/double/quad/extended conversions.

## Risks
Subnormal normalization and NaN payload propagation are the sensitive paths. Macro mismatches between source and destination formats would produce bitwise-wrong results without type errors.

## Test/Build Signals
Build signal is successful macro specialization and export of `__extendhfsf2` plus aliases. Tests should cover zero, negative zero, smallest subnormal, largest finite source, infinities, quiet/signaling NaNs, and ordinary values.
