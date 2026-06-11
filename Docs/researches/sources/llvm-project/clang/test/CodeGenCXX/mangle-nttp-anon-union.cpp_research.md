# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-nttp-anon-union.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-nttp-anon-union.cpp`
Purpose: C++20 structural NTTP test for objects containing anonymous unions/structs/bases. `wrapper1`-`wrapper6` plus `dummy<auto>` cover zero-initialized and explicitly initialized values, and the file checks both raw manglings and demangled forms via `llvm-cxxfilt`. Integration role: validates how Clang selects the meaningful member path inside anonymous aggregates for NTTP serialization. Risk/study: anonymous members make “which field name is canonical” the core ABI question.
