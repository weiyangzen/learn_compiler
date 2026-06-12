# Research: sources/llvm-project/bolt/lib/Core/BinaryBasicBlock.cpp

## Purpose

`BinaryBasicBlock.cpp` implements low-level `BinaryBasicBlock` behavior: CFG edge maintenance, successor validation, CFI state lookup, jump-table successor updates, branch manipulation, execution-count scaling, diagnostics, size estimation, and block splitting.

## Important APIs and Data Structures

- Ordering compares block `Index`.
- CFG queries include `hasCFG()`, `isEntryPoint()`, `hasInstructions()`, `getJumpTable()`, `getSuccessor()`, and `getLandingPad()`.
- Instruction helpers include pseudo counting, first/last non-pseudo lookup, branch analysis, terminator queries, branch/tail-call insertion, call counting, and size estimation.
- CFG mutation APIs include `addSuccessor()`, `replaceSuccessor()`, `removeAllSuccessors()`, `removeSuccessor()`, predecessor helpers, `swapConditionalSuccessors()`, `updateJumpTableSuccessors()`, and `splitAt()`.
- Profile helpers include `adjustExecutionCount()` and `getBranchStats()`.

## Control Flow

Successor changes update both successor/branch-info vectors and predecessor vectors. `validateSuccessorInvariants()` compares CFG edges against either jump-table entries or decoded terminators, warning and dumping the function on mismatch. `getCFIStateAtInstr()` scans backward through instructions and folds remember/restore CFI state pairs. `splitAt()` creates a new block, moves successors to it, links the original to the new block, computes CFI state at the split point, and transfers trailing instructions.

## Dependencies

The implementation depends on `BinaryFunction`, `BinaryContext`, target-specific `MCPlusBuilder`, `JumpTable`, `MCInst`, CFI instructions, LLVM containers, and error codes.

## Integration Points

Basic blocks are the unit consumed by CFG construction, branch relaxation, block layout, profile attribution, jump-table analysis, and final emission. `BinaryFunction` owns blocks and provides target-specific context needed by this implementation.

## Risks

Successor and branch-info vectors must remain aligned. Duplicate predecessors are possible, so removal must honor the `Multiple` flag. Jump-table validation assumes successors do not reference overlapping jump tables. CFI state reconstruction relies on balanced remember/restore sequences. Splitting at the wrong instruction can create incorrect CFI or execution-count propagation.

## Test and Build Signals

Build signals include compilation against block/function headers and target builders. Behavioral signals include valid CFG invariants after transformations, accurate branch stats, correct jump-table successor sets, stable pseudo counts in debug builds, correct block splitting, and emitted code with valid CFI/unwind behavior.
