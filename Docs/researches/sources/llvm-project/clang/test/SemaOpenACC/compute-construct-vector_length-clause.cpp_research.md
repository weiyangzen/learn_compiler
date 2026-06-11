# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-vector_length-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-vector_length-clause.cpp`
Purpose: C++ conversion/instantiation coverage for `vector_length`. It uses the same conversion fixtures as `num_workers` and checks invalid structs, incomplete classes, scoped enums, explicit-only conversions, ambiguous conversions, and dependent/static integer providers in `HasInt`. Integration role: ensures `vector_length` uses the same integer-expression Sema as the rest of the tuning clauses. Study note: nearly a one-to-one oracle for expected C++ conversion diagnostics.
