# Research: sources/linux/arch/mips/math-emu/dp_cmp.c

## Purpose
- Implements IEEE754 double-precision comparisons with support for ordered/unordered predicates and signaling behavior.

## Important APIs/Data Structures
- `ieee754dp_cmp()` accepts two `union ieee754dp` operands plus a comparison mask and a signaling flag.
- It uses integer-ordered encodings of the bit patterns after normalizing sign handling to compare non-NaN values.

## Control Flow
- The function clears exception state, treats any NaN as unordered with optional invalid-operation signaling, otherwise compares transformed signed values against the requested predicate mask.

## Dependencies
- Depends on the shared IEEE754 class helpers and comparison predicate constants.

## Integration Points
- `cp1emu.c` uses it for classic compare instructions and for MIPS R6 predicate-generating compare forms.

## Risks
- Ordered/unordered and signaling-vs-quiet distinctions are architecturally sensitive; errors here show up as wrong branch or condition-code behavior.

## Test/Build Signals
- Coverage should include quiet and signaling NaNs, signed zero, equal-magnitude opposite-sign values, and every predicate class.
