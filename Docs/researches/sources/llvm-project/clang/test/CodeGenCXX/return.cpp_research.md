# Research: sources/llvm-project/clang/test/CodeGenCXX/return.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/return.cpp`
Checks how missing returns lower under default strict-return versus `-fno-strict-return`, including plain scalars, enums, trivial/non-trivial records, and lambdas. The key integration point is whether CodeGen emits `llvm.trap`/`unreachable` or an undefined/trivial return value, with destructor-bearing returns intentionally still using strict UB optimization.
