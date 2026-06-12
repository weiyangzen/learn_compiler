# Research: sources/llvm-project/bolt/lib/Passes/AllocCombiner.cpp

## Purpose
`AllocCombiner.cpp` implements `AllocCombinerPass`, a stack-frame optimization helper that coalesces adjacent stack-pointer adjustments separated only by instructions indifferent to the stack pointer. It reduces redundant empty stack allocation/deallocation space after frame optimization is enabled.

## Important APIs/Data Structures
- `AllocCombinerPass::runOnFunctions(BinaryContext &BC)` gates the pass on `opts::FrameOptimization`.
- `AllocCombinerPass::combineAdjustments(BinaryFunction &BF)` walks blocks in reverse.
- `getStackAdjustmentSize` uses `MCPlusBuilder::evaluateStackOffsetExpr`.
- `isIndifferentToSP` filters CFI and instructions that do not use, define, or implicitly touch the stack pointer.
- Counters include `NumCombined`, `DynamicCountCombined`, and `FuncsChanged`.

## Control Flow
The pass visits only simple CFG functions that are not ignored. Within each block it scans instructions from bottom to top, tracking the previous stack-sensitive instruction. If the current instruction and previous tracked instruction are both stack adjustments and the previous adjustment can be evaluated, the current immediate is updated to absorb the previous adjustment. The previous instruction is queued for erasure and removed after the reverse scan.

## Dependencies
It depends on target-specific stack semantics in `MCPlusBuilder`, instruction descriptors from `MCInstrInfo`, register information from `MCRegisterInfo`, BOLT basic-block mutation APIs, and the frame optimization command-line option defined elsewhere.

## Integration Points
The combiner is designed to run as part of the frame optimization pipeline, after transformations can create redundant stack adjustments. It modifies instruction immediates in place and reports dynamic count based on block execution counts.

## Risks
- Correctness depends on `isIndifferentToSP` conservatively identifying all SP-sensitive instructions.
- The scan is block-local and cannot combine across basic-block boundaries.
- Immediate update semantics are target-specific; `isSUB` flips adjustment sign.
- It assumes `evaluateStackOffsetExpr` can model the relevant stack adjustment forms.

## Test/Build Signals
Tests should include adjacent `sub/add` stack adjustments separated by CFI or unrelated instructions, cases with implicit SP use/def that must block combining, reverse-order deletion, and `-frame-opt=none` early exit. The file is built through `LLVMBOLTPasses`.
