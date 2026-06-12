# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_add_impl.inc

## Purpose
Provides the shared implementation template for soft-float addition/subtraction specializations.

## Important APIs/Data Structures
Defines inline helpers over `fp_t`, `rep_t`, exponent/significand masks, and rounding-mode support from `fp_mode.h`. Including files select precision before inclusion.

## Control Flow
The algorithm handles NaNs/infinities/zeros, orders operands by magnitude, aligns significands with sticky bits, adds or subtracts depending on signs, normalizes the result, rounds according to the active/default mode, and packs the final representation.

## Dependencies
Depends on `fp_lib.h` and `fp_mode.h`, both expected to be configured by the including specialization.

## Integration Points
Integrated by precision-specific add/sub builtin source files outside this work item; this report covers the reusable template itself.

## Risks
Alignment and sticky-bit handling are subtle; small mistakes affect cancellation, subnormals, and halfway rounding. Template macros must be defined consistently by includers.

## Test/Build Signals
Build signals come from all precision-specific includers compiling. Tests should cover cancellation, huge exponent gaps, signed zeros, subnormals, infinities, NaNs, and rounding-mode-sensitive additions.
