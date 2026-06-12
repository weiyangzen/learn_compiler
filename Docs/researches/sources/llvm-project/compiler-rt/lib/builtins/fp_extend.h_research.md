# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_extend.h

## Purpose
Defines format metadata and helper macros for floating-point widening conversions across half, bfloat16, single, double, x87 extended, and quad formats.

## Important APIs/Data Structures
The header maps selected `SRC_*` and `DST_*` macros to representation types, exponent/significand widths, masks, implicit bits, quiet bits, and count-leading-zero helpers.

## Control Flow
There is no standalone runtime flow. Including conversion templates use these constants to decode a source representation and construct a destination representation.

## Dependencies
Depends on `int_lib.h` for fixed-width integer types and compiler-rt ABI helpers.

## Integration Points
Integrated by floating extension implementation templates and the listed `extend*` wrappers through shared conversion code.

## Risks
Macro configuration errors can silently select the wrong floating format. The x87 and bfloat16 cases have layout differences that must remain explicit.

## Test/Build Signals
Build signals are successful inclusion for every source/destination pair. Tests should verify bit-exact conversion metadata by exercising the public `extend*` helpers.
