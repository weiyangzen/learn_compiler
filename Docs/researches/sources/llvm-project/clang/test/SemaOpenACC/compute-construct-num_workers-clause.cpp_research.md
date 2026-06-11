# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_workers-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_workers-clause.cpp`
Purpose: C++ coverage for `num_workers` integer-expression semantics. It tests invalid structs/enums, incomplete classes, implicit conversions, explicit-only conversions, ambiguous conversions, and dependent/static members in `HasInt` through `TestInst`. Integration role: locks C++ conversion behavior for single-expression integer clauses. Study note: compare with `vector_length`; the files are nearly parallel and expose shared helper behavior.
