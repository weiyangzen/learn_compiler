# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/switch16.S

## Purpose
Implements the Thumb switch-table dispatch helper for signed halfword displacement entries.

## Important APIs/Data Structures
Exports private helper `__switch16`. The compiler calls it with `r0` as the case index and `lr` pointing at the inline table.

## Control Flow
The helper loads the table count from just before `lr`, compares the requested index to that count, selects either the indexed displacement or the final default displacement, adds the displacement to `lr`, and branches to the computed target.

## Dependencies
Includes `../assembly.h`. It depends on `assembly.h`, Thumb interworking through `bx`, and the compiler-emitted table layout documented in the file comments.

## Integration Points
Compiler-generated Thumb switch lowering can branch-and-link to this helper, place the compact table immediately after the call site, and keep the table position-independent.

## Risks
Risks are table alignment and offset-size assumptions, signed versus unsigned byte handling, out-of-range default selection, and maintaining `lr` as the table base.

## Test/Build Signals
Build signals are successful assembly and private symbol visibility. Runtime tests should exercise first, middle, last, and out-of-range indices with tables containing positive and negative displacements.

## Source Notes
This report is based on the listed file only. The file has 46 source lines. Exported or macro-level symbols detected here: `__switch16`. Includes detected here: `../assembly.h`.
