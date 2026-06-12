# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_cdcmp.S

## Purpose
Implements ARM EABI double comparison helpers that return results in APSR flags.

## Important APIs/Data Structures
Exports `__aeabi_cdcmpeq`, `__aeabi_cdcmple`, and `__aeabi_cdrcmple`; uses `APSR_Z` and `APSR_C` flag masks.

## Control Flow
`cdcmpeq` checks for NaN before tailing to `cdcmple`; `cdcmple` calls double compare predicates for less-than and equal, then writes APSR flags; reversed compare swaps register pairs.

## Dependencies
Includes `../assembly.h`; calls `__aeabi_cdcmpeq_check_nan`, `__aeabi_dcmplt`, and `__aeabi_dcmpeq`.

## Integration Points
Supports RTABI conditional floating-point comparisons used by ARM compilers.

## Risks
Must preserve r0-r11 per RTABI and handle PAC/BTI return sequences correctly.

## Test/Build Signals
Tests should inspect flags for less/equal/greater/unordered and build Thumb1, Thumb2, PAC, and non-PAC variants.
