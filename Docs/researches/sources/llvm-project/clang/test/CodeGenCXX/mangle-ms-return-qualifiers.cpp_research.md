# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-return-qualifiers.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-return-qualifiers.cpp`
Purpose: exhaustive MS ABI matrix for return-type qualifiers across scalars, pointers, references, classes, templates, enums, structs, member pointers, function pointers, and `__restrict`. Symbols `a1`-`h1` deliberately vary only return type to lock the encoding rules down. Integration role: complements the argument-qualifier suite by checking a distinct, MS-specific return-type space. Risk: return-type qualifiers are frequently stripped by generic type canonicalization unless handled carefully.
