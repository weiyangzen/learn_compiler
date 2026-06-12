# Research: sources/llvm-project/bolt/include/bolt/Passes/ThreeWayBranch.h

## Purpose
Declares a pass for optimizing three-way branch patterns made from one comparison and two conditional jumps. It rewrites block order, successors, conditions, and destinations to improve branch layout.

## Important APIs/Data Structures
`ThreeWayBranch` derives from `BinaryFunctionPass`, tracks `BranchesAltered`, and provides private `shouldRunOnFunction()` plus `runOnFunction()` helpers.

## Control Flow
`runOnFunctions()` filters functions, detects eligible three-way branch structures, changes block ordering and branch conditions/destinations, and increments alteration stats.

## Dependencies
Depends on `BinaryPasses.h`, target branch inversion/condition helpers, CFG successor replacement, and profile/layout information.

## Integration Points
Complements basic-block reordering and loop inversion by handling a specific compare/two-jump pattern. It mutates CFG and branch instructions before final layout.

## Risks
The pass must preserve compare flag semantics across both conditional jumps. Incorrect pattern recognition or condition replacement can swap outcomes.

## Test/Build Signals
Signals include altered-branch counts, expected block order in dumps, and semantic tests where all three branch outcomes still reach their original destinations.
