# Research: sources/llvm-project/bolt/include/bolt/Passes/ReachingInsns.h

## Purpose
Defines a simple reaching-instructions analysis that propagates the set of instructions seen along forward or backward paths. It is also used to identify loop membership when an instruction reaches the first instruction of its own block.

## Important APIs/Data Structures
`ReachingInsns<Backward>` derives from `InstrsDataflowAnalysis` and stores an `InsnToBB` map. Public APIs include `isInLoop(const BinaryBasicBlock &)`, `isInLoop(const MCInst &)`, and `run()`.

## Control Flow
`preflight()` indexes all instructions and their parent blocks. Starting states are empty, confluence is union, and `computeNext()` gens the current non-CFI instruction. Backward mode uses the same transfer direction through the base template parameter.

## Dependencies
Depends on `DataflowAnalysis.h`, BOLT CFG/instruction storage, and command-line timing declarations.

## Integration Points
Exposed by `DataflowInfoManager` in forward and backward forms. Passes can query loop-like reachability without building a separate loop analysis for simple cases.

## Risks
`isInLoop()` asserts on empty basic blocks, so callers must avoid or normalize empty blocks. Results become stale after instruction or block movement unless invalidated.

## Test/Build Signals
Signals include correct loop detection for blocks in cycles, no assertion on functions passed to clients, and distinct annotation names for forward and backward analyses.
