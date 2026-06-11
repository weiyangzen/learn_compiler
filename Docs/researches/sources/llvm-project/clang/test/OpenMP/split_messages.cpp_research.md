# Research: sources/llvm-project/clang/test/OpenMP/split_messages.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_messages.cpp`
Comprehensive parser/Sema diagnostics for `split` and its `counts` clause in C++17 OpenMP 6.0 mode. It covers malformed clause syntax, duplicate `counts`, illegal extra clauses like `collapse`, non-canonical loop conditions, zero or multiple `omp_fill` markers, non-ICE operands, non-loop associated statements, and extra trailing tokens. Dependencies are parser, canonical-loop checks, constant-expression evaluation, and directive clause validation. Risks are diagnostic wording/order drift and incomplete enforcement of the “exactly one `omp_fill`” rule; this is the main negative test for front-end usability.
