# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryBasicBlock.h

## Purpose
`BinaryBasicBlock` models a low-level BOLT basic block: a sequence of `MCInst`/MCPlus instructions plus CFG edges, branch profile data, exception edges, input/output address ranges, alignment, CFI state, and split-fragment placement. It is the node type for `BinaryFunction` CFGs.

## Important APIs/Data Structures
`BinaryBranchInfo` stores edge execution count and misprediction count. `InstructionListType` stores instructions; predecessor/successor lists store CFG edges; `BranchInfo` is kept parallel to successors. `Throwers` and `LandingPads` represent exception handling relationships. Input and output ranges are stored as pairs of offsets/addresses, and `LocSymsTy` maps input instruction offsets to output symbols for address translation.

Key APIs include instruction iterators and mutators, CFG iterators, `addSuccessor`, `replaceSuccessor`, `removeSuccessor`, `moveAllSuccessorsTo`, branch analysis helpers, profile helpers, split/cold fragment flags, CFI state access, size estimation, jump table lookup, and `validateSuccessorInvariants`.

## Control Flow
A block is created and owned by `BinaryFunction`, populated with instructions, then wired into CFG lists through successor APIs that also maintain predecessor lists and branch-info parallelism. Analyses query terminators, branch stats, CFI state, and jump table references. Transformations insert/erase/replace instructions, split blocks, update successors, and eventually set output address ranges during emission or size calculation.

## Dependencies
The header depends on BOLT `FunctionLayout`, `MCPlus`, `BinaryFunction`, `JumpTable`, LLVM `MCInst`, `MCSymbol`, `GraphTraits`, `ErrorOr`, and raw streams. It also uses `LLVM_ON_UNIX` for a Linux size-class static assertion.

## Integration Points
`BinaryFunction` is the exclusive manager and friend of block construction, labels, indices, and lifecycle. LLVM graph algorithms can traverse block CFGs through `GraphTraits<BinaryBasicBlock *>` and inverse traits. `BinaryDomTree` and loop analysis use these graph traits. Emission and debug translation consume output ranges and location symbols.

## Risks
Many methods assert that the parent function has instructions or CFG, so using a block in the wrong `BinaryFunction::State` is unsafe. Successors and `BranchInfo` must stay aligned. Duplicate predecessors/successors are possible in awkward CFGs and require careful removal semantics. `COUNT_INFERRED` equals `COUNT_NO_PROFILE`, so interpretation depends on context.

## Test/Build Signals
Useful validation includes CFG invariant checks, branch fixup tests, block split tests, profile propagation tests, exception landing-pad tests, and address-translation tests. Compile-time signal includes the Unix static assertion keeping `BinaryBasicBlock` within a 256-byte size class.
