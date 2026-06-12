# Research: sources/llvm-project/compiler-rt/lib/builtins/adddf3.c

## Purpose
Provides the generic software floating-point addition entry point `__adddf3` for double values. On ARM EABI hard-float builds it also exposes the matching AEABI addition wrapper.

## Important APIs/Data Structures
Defines `DOUBLE_PRECISION` before including `fp_add_impl.inc`, which supplies `__addXf3__`. Exports `COMPILER_RT_ABI double __adddf3(double a, double b)` and conditionally `AEABI_RTABI double __aeabi_dadd(double, double)`.

## Control Flow
The public function simply delegates to the shared addition implementation. The optional AEABI wrapper delegates back to `__adddf3`, preserving one behavioral implementation for both symbol names.

## Dependencies
Depends on `fp_add_impl.inc`, which in turn relies on the floating-point helper configuration selected by the precision macro and compiler-rt ABI macros.

## Integration Points
Called by compiler-generated code when hardware addition is unavailable or an ABI requires a runtime helper. The ARM EABI alias connects C compiler output using AEABI names to compiler-rt's generic implementation.

## Risks
Correctness depends almost entirely on the included implementation handling NaNs, infinities, signed zero, denormals, rounding, and exception semantics. Wrapper drift between generic and AEABI symbols would create ABI-specific inconsistencies.

## Test/Build Signals
Build selection is controlled by target floating-point configuration and ARM EABI macros. Unit signals should include IEEE-754 edge cases and ARM wrapper symbol linkage.
