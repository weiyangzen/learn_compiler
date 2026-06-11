# Research: sources/llvm-project/llvm/include/llvm/Analysis/SyntheticCountsUtils.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/SyntheticCountsUtils.h`
Purpose: generic utilities for propagating synthetic entry counts through a call graph or summary graph. Important symbols: template `SyntheticCountsUtils<CallGraphType>`, aliases `Scaled64`, `NodeRef`, `EdgeRef`, `SccTy`, callback types `GetProfCountTy` and `AddCountTy`, and entrypoint `propagate`; private `propagateFromSCC` signals SCC-aware handling. Dependencies are `GraphTraits`, `function_ref`, `ScaledNumber<uint64_t>`, and STL vectors, so the algorithm is graph-generic rather than IR-specific. Risks/study notes: source/edge separation in `GetProfCountTy` exists because some edge refs lack back-pointers; correctness depends on caller-supplied edge counts and SCC treatment for recursion/cycles.
