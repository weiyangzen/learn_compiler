# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/dnan2.c

## Purpose
Implements 64-bit IEEE NaN propagation for binary ARM soft-float operations.

## Important APIs/Data Structures
Exports `__compiler_rt_dnan2`. Inputs are raw IEEE encodings `a` and `b`; the return value is the selected output NaN with signaling NaNs quieted by setting bit 51.

## Control Flow
The function left-shifts each operand to discard the sign bit, biases the quiet/signaling bit position, checks signaling NaNs first, then quiet NaNs, and gives the first operand priority when both inputs are the same NaN class.

## Dependencies
Includes `stdint.h`. It uses fixed-width integer arithmetic only.

## Integration Points
Soft-float arithmetic assembly branches to this helper from uncommon NaN paths to match ARM hardware FP NaN priority rules.

## Risks
Risks include off-by-one thresholds in the shifted encoding tests, losing NaN payload/sign preservation, or changing signaling versus quiet priority.

## Test/Build Signals
Build signals are ordinary C compilation with `stdint.h`. Runtime tests should cover both operands signaling, both quiet, mixed signaling/quiet, payload preservation, and first-operand priority.

## Source Notes
This report is based on the listed file only. The file has 45 source lines. Exported or macro-level symbols detected here: `__compiler_rt_dnan2`. Includes detected here: `stdint.h`.
