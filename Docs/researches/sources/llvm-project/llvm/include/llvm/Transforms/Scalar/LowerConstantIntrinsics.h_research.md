# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerConstantIntrinsics.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerConstantIntrinsics.h`
Purpose: declares utility and pass for lowering remaining constant/objectsize-style intrinsics. Key symbols: free function `lowerConstantIntrinsics`, `LowerConstantIntrinsicsPass`. Dependencies: `TargetLibraryInfo`, optional `DominatorTree`, function PM. Integration: complements instsimplify/instcombine by forcing residual constant intrinsics to constants and enabling branch cleanup. Risks/study notes: pass explicitly lowers even when values are unknown/nonconstant, so semantics are about conservative constant materialization rules defined elsewhere.
