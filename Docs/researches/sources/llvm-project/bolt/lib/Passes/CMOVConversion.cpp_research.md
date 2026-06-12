# Research: sources/llvm-project/bolt/lib/Passes/CMOVConversion.cpp

## Purpose
`CMOVConversion.cpp` implements an x86-specific pass that converts eligible branch hammocks into conditional-move sequences. It targets hot, biased, mispredicted conditional branches where replacing control flow with data flow can reduce branch mispredictions.

## Important APIs/Data Structures
- `CMOVConversion::runOnFunctions` gates execution to x86 and iterates optimizable functions.
- `CMOVConversion::runOnFunction` performs reverse-postorder conversion and accumulates stats.
- Helper functions include `isIfThenSubgraph`, `matchCFGSubgraph`, `canConvertInstructions`, `convertMoves`, `calculateMispredictionRate`, and `calculateConditionBias`.
- `CMOVConversion::Stats` tracks static/dynamic possible and performed conversions plus possible/removed mispredictions.

## Control Flow
The pass scans blocks in post-order. A candidate block must be non-empty, hot, have exactly two successors, have no jump table, and end in a conditional branch. Its successors must form an if-then hammock where one branch executes a small move-only block and rejoins the other successor. If target-specific `convertMoveToConditionalMove` can convert the conditional block, and profile thresholds for bias and misprediction are satisfied, the branch is erased, the conditional block's moves are converted into cmovs and appended, the join block is appended, successors are transferred, and the now-merged blocks are invalidated.

## Dependencies
The pass depends on x86 support in `MCPlusBuilder` for condition-code handling and move-to-cmov conversion, `BinaryBasicBlock` CFG/profile APIs, LLVM post-order traversal, and BOLT pass filtering.

## Integration Points
The conversion mutates CFG and instruction bodies before later branch/layout cleanup. It reports global and per-function statistics when verbosity is high. It uses profile branch counts and misprediction counts when available, with options allowing thresholds to be disabled by negative values.

## Risks
- The pass exits the process if run on a non-x86 context.
- Stack-memory operand conversion is hidden and marked potentially unsafe unless explicitly enabled.
- Correctness depends on exact hammock recognition and conservative instruction convertibility.
- It invalidates and erases blocks after merging; downstream passes must see canonicalized CFG.

## Test/Build Signals
Tests should include convertible and non-convertible hammocks, branch direction inversion, stack-memory operand gating, profile threshold boundaries, missing profile cases, jump-table exclusion, and final CFG validation after block erasure. Build coverage is through `LLVMBOLTPasses`.
