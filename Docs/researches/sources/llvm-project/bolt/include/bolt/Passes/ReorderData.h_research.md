# Research: sources/llvm-project/bolt/include/bolt/Passes/ReorderData.h

## Purpose
Declares a pass that reorders data symbols within sections using memory profile counts or function association. It aims to improve data locality while respecting symbols that cannot be moved.

## Important APIs/Data Structures
`ReorderData` derives from `BinaryFunctionPass`. `DataOrder` is a vector of `(BinaryData *, count)` pairs. The pass stores `BinaryDataCounts` and helpers for base order, count-based order, function-based order, printing, section-order application, and unmoveable-symbol marking.

## Control Flow
`runOnFunctions()` assigns memory data counts, computes a new order per section using the selected policy, marks symbols that cannot move, prints selected order ranges, and applies section ordering to output sections.

## Dependencies
Depends on `BinaryPasses.h`, `BinaryContext`, `BinarySection`, `BinaryData`, memory profile data, and function map data when sorting by function.

## Integration Points
Consumes memory event profile from `DataReader`/`DataAggregator` and modifies emitted data section layout. It coordinates with relocation handling because moved data symbols require correct reference updates.

## Risks
Moving ambiguous or externally constrained data can break references; the pass has explicit unmoveable-symbol handling for this reason. Memory profiles may be sparse or unrepresentative.

## Test/Build Signals
Signals include reordered data sections, printed symbol orders, memory-profile counts assigned to `BinaryData`, and no relocation or ambiguous-reference failures after layout.
