# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerExpectIntrinsic.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerExpectIntrinsic.h`
Purpose: declares lowering of `llvm.expect` to branch-weight metadata. Key symbols: `LowerExpectIntrinsicPass`, `LLVM_ABI run`. Dependencies: function PM. Integration: early probability/frequency pipeline step that removes expect intrinsics after converting them to metadata. Risks/study notes: branch metadata becomes the downstream contract; after this pass, later passes no longer see intrinsic calls.
