# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_cfcmp.S

## Purpose
Implements ARM EABI single-precision comparison helpers that communicate through APSR flags.

## Important APIs/Data Structures
Exports `__aeabi_cfcmpeq`, `__aeabi_cfcmple`, and `__aeabi_cfrcmple`; defines APSR Z and C masks.

## Control Flow
Checks unordered cases, calls `__aeabi_fcmplt` and `__aeabi_fcmpeq`, sets APSR for less/equal/greater/unordered, and swaps operands for reversed compare.

## Dependencies
Includes `../assembly.h`; calls the C NaN checker and single-precision compare helpers.

## Integration Points
Required by ARM RTABI for conditional float comparisons emitted by compilers.

## Risks
Flag writes are the ABI result; ordinary return-value tests are insufficient to validate behavior.

## Test/Build Signals
Need flag-sensitive tests and PAC/BTI/Thumb configuration coverage.
