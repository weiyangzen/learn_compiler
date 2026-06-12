# Research: sources/linux/include/drm/intel/pick.h

## Purpose
Provides preprocessor helpers for selecting numeric values from compact lists or evenly spaced ranges by index.

## Important APIs/Data Structures
Macros include `_PICK_EVEN`, `_PICK_EVEN_2RANGES`, and `_PICK`, with helper indirection for variable arguments. They operate on `u32` constant-array selection or arithmetic interpolation.

## Control Flow
There is no runtime control flow beyond the resulting expression. Callers use the macros to map small hardware indexes to register offsets, bit positions, or other constant values.

## Dependencies
Depends on `u32` being available from including context; otherwise it is pure preprocessor arithmetic.

## Integration Points
Integrates with Intel register definition style where many registers repeat at regular offsets or across two regular ranges.

## Risks
The macros assume valid indexes. Out-of-range indexes into `_PICK` create invalid array access expressions, and range arithmetic must match actual hardware spacing.

## Test/Build Signals
Build signals include compile-time expression validity. Runtime signals are indirect: register access lands on expected offsets when indexed macros use these helpers.
