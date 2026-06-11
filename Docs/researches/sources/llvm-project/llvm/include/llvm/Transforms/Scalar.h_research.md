# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar.h`
Purpose: umbrella legacy-pass factory header for scalar transformations. Key symbols: numerous `create*Pass` factories, `InferAddressSpacesID`, `SimplifyCFGOptions`/callback overload for CFG simplification. Dependencies: legacy `Pass`/`FunctionPass`, `SimplifyCFGOptions`, `<functional>`. Integration: central legacy-PM construction API for scalar optimization pipeline assembly. Risks/study notes: this is declaration-only but still important for pipeline ABI/stability; options exposed here are coarse-grained compared with newer per-pass class APIs.
