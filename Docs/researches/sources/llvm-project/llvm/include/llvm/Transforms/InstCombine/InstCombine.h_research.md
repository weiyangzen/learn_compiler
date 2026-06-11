# Research: sources/llvm-project/llvm/include/llvm/Transforms/InstCombine/InstCombine.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/InstCombine/InstCombine.h`
- Purpose: public pass interface for InstCombine in both new and legacy pass managers.
- Important symbols: `InstCombineDefaultMaxIterations`, `InstCombineOptions` (`VerifyFixpoint`, `MaxIterations`), `InstCombinePass`, legacy `InstructionCombiningPass`, and `createInstructionCombiningPass()`.
- Dependencies/integration: function pass with internal `InstructionWorklist`; comments emphasize CFG-preserving canonicalization and expectation of subsequent DCE.
- Risks/study notes: fixpoint verification and iteration caps are the only public knobs; because this pass is pervasive, these options directly affect compile time and canonicalization completeness.
