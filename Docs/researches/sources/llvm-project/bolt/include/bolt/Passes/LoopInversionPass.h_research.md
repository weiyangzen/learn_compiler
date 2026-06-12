# Research: sources/llvm-project/bolt/include/bolt/Passes/LoopInversionPass.h

## Purpose
Declares a loop inversion pass that swaps loop header/test and body blocks when profile data suggests a better layout. The transformation reduces steady-state loop branches by making the loop body fall through to the test pattern.

## Important APIs/Data Structures
`LoopInversionPass` derives from `BinaryFunctionPass`, exposes `getName()` as `loop-inversion-opt`, and provides global `runOnFunctions()` plus per-function `runOnFunction()`.

## Control Flow
The pass searches for a layout shaped as preheader, compare/conditional branch, loop body, backedge, and exit. It swaps header/body placement and adjusts conditional branch polarity/destinations depending on profile information.

## Dependencies
Depends on `BinaryPasses.h`, CFG successor/predecessor data, branch inversion support from `MCPlusBuilder`, and block execution counts.

## Integration Points
Runs with other layout-improving passes such as block reordering, tail duplication, and three-way branch optimization. It mutates function layout and branch instructions.

## Risks
Pattern matching must avoid irreducible or multi-exit loops not represented by the simple shape. Incorrect branch inversion or successor replacement can create wrong fallthrough paths.

## Test/Build Signals
Signals include transformed loop layouts in function dumps, preserved loop execution behavior, and profile-guided selection avoiding inversions that increase hot-path jumps.
