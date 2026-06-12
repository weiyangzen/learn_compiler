# Research: sources/llvm-project/bolt/lib/Passes/LoopInversionPass.cpp

## Purpose

`LoopInversionPass.cpp` implements a small layout optimization that swaps specific loop-related basic blocks so the more likely path has the preferred fallthrough/order relationship. It is profile-dependent and only runs when basic-block reordering is enabled.

## Important APIs/Data Structures

The pass exposes `LoopInversionPass::runOnFunction` and `runOnFunctions`. It uses `BinaryFunction` layout indices, `BinaryBasicBlock` predecessor/successor counts, branch-info counts, fragment numbers, and `BinaryFunction::BasicBlockOrderType`. Options include external `opts::ReorderBlocks` and hidden `loop-inversion-opt`.

## Control Flow

`runOnFunction` exits for functions with fewer than three layout blocks or without valid profile. It updates layout indices and scans layout blocks. A candidate block must have exactly one predecessor and one successor, and its predecessor and successor must be the same loop header-like block. The block and successor cannot be the same block, neither can be index zero, the successor must have two successors, and both blocks must belong to the same fragment.

The pass finds the successor's other outgoing block, compares loop-back count against exit count, and decides whether the current order is suboptimal. If so, it swaps layout indices between the two blocks. After scanning, if any swap occurred, it sorts blocks by layout index and updates the function layout.

`runOnFunctions` exits if block reordering is disabled or the loop inversion option is false. Otherwise it runs in parallel over optimizable functions and reports the number modified.

## Dependencies

The file includes `LoopInversionPass.h` and `ParallelUtilities.h`. It depends on `ReorderBasicBlocks::LayoutType`, `BinaryFunctionPass::shouldOptimize`, LLVM sorting, atomics, and branch profile data.

## Integration Points

The pass updates only `BinaryFunction` layout order, not instructions or CFG edges. It fits into the broader block-layout pipeline by checking `opts::ReorderBlocks` and preserving fragment boundaries. It reports modified function count through `BC.outs()`.

## Risks

The heuristic assumes a narrow one-predecessor/one-successor block adjacent to a two-successor loop block. Incorrect profile counts can produce worse layout. The pass swaps layout indices during iteration and then sorts, so stale indices must be refreshed at the start. It avoids crossing fragment boundaries and index-zero entry placement, reducing risk to hot/cold layout and entry semantics.

## Test/Build Signals

The visible signal is `BOLT-INFO: <N> Functions were reordered by LoopInversionPass`. Tests should cover disabled reorder mode, disabled hidden option, no-profile skip, small-function skip, loop-count-less-than-exit and loop-count-greater-than-exit cases, fragment mismatch skip, entry-index skip, and successful layout update.

