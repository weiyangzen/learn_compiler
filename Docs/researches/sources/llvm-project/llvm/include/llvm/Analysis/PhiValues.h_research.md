# Research: sources/llvm-project/llvm/include/llvm/Analysis/PhiValues.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/PhiValues.h`
- Purpose: lazily computes and caches the non-phi underlying values reachable through phi graphs in a function.
- Important symbols: `PhiValues`, `ValueSet`, `getValuesForPhi`, `invalidateValue`, `releaseMemory`, `DepthMap`, `NonPhiReachableMap`, `ReachableMap`, `PhiValuesCallbackVH`, analysis/printer/wrapper pass classes.
- Dependencies: uses `DenseMap`, `DenseSet`, `SmallSetVector`, `ValueHandle`, and both old/new pass manager APIs.
- Integration role: reusable analysis for passes that need flattened phi provenance without repeatedly traversing SCCs.
- Risks/study notes: cache correctness depends on explicit invalidation when phi operands change; the callback handle protects against deleted/replaced values, but operand mutation without notification is documented as unsupported.
