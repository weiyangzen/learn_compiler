# Research: sources/llvm-project/clang/test/SemaCXX/warn-cast-function-type.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-cast-function-type.cpp`
Purpose: non-strict counterpart to the previous file, accepting more ABI-compatible casts such as enum-underlying-type matches and some varargs cases while still warning on clearly incompatible signatures. Symbols match the strict file. Integration role: baseline function-cast diagnostic behavior. Study note: comparing this file with the strict variant shows exactly which cases strict mode adds.
