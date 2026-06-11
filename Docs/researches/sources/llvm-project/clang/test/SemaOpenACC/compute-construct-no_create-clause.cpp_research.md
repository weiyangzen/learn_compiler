# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-no_create-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-no_create-clause.cpp`
Purpose: C++ mirror for compute `no_create`, with template and NTTP coverage. `TemplUses` and `NTTP` show accepted dependent arrays/pointers and delayed rejection of non-reference constants. Integration role: confirms `no_create` inherits the same dependent-varlist semantics as the other data-motion clauses. Study note: this file is mostly parity coverage rather than clause-specific novelty.
