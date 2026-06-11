# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-vector-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-vector-clause.cpp`
Purpose: semantic matrix for `vector` clause legality and its interaction with `vector_length` and nested loop clauses. Important symbols/config: template `TemplUses<T,I>`, allowed/disallowed argument forms per construct, `kernels loop vector(I) vector_length(t)` conflicts, and region-nesting restrictions against inner `vector/worker/gang`. Dependencies/integration: checks clause appertainment, argument grammar, cross-clause exclusivity, and nested parallelism restrictions tied to vectorized regions. Risks/study notes: strong policy test; many diagnostics depend on whether the enclosing construct is `loop`, `parallel loop`, or `kernels loop`.
