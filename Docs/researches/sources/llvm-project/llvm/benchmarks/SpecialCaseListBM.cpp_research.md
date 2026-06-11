# Research: sources/llvm-project/llvm/benchmarks/SpecialCaseListBM.cpp

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/benchmarks/SpecialCaseListBM.cpp`
- Purpose: benchmarks `llvm::SpecialCaseList` creation and query performance across exact-match and glob-heavy rule sets of varying sizes.
- Key symbols: deterministic generators (`RNG_SEED`, `genFiles`, `genGlob*`), `makeSpecialCaseList`, and three benchmark families: build cost, positive lookup, negative lookup.
- Dependencies/integration: relies on `MemoryBuffer`, `SpecialCaseList::create`, and Google Benchmark; generated rules are `src:<pattern>` lines.
- Risks/study notes: assertions abort on parser failure; “false” queries mutate one character to `_`, which may accidentally still match wildcard-heavy patterns, so the benchmark measures lookup cost more than strict miss guarantees.
