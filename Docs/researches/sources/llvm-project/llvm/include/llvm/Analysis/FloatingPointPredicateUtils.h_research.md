# Research: sources/llvm-project/llvm/include/llvm/Analysis/FloatingPointPredicateUtils.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/FloatingPointPredicateUtils.h`
- Purpose: LLVM-IR specialization layer over generic floating-point predicate utilities in SSA context.
- Important symbols: alias `FloatingPointPredicateUtils`, explicit specializations `queryDenormalMode`, `lookThroughFAbs`, `matchConstantFloat`, and inline wrappers `fcmpToClassTest` / `fcmpImpliesClass`.
- Dependencies: `GenericFloatingPointPredicateUtils`, `SSAContext`, `APFloat`, FP-class types.
- Integration role: lets analyses transform `fcmp` predicates into `llvm.is.fpclass`-style reasoning with LLVM-specific floating-point environment queries.
- Risks/study notes: the first `fcmpToClassTest` inline wrapper visibly passes `LookThroughSrc = true` in the call expression, which overwrites the parameter and always passes `true`; that looks like a likely bug or at least a surprising API mismatch worth checking in implementation/tests.
