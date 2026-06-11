# Research: sources/llvm-project/clang/test/Frontend/compiler-options-dump.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/compiler-options-dump.cpp`
Purpose: checks `-compiler-options-dump` reports language features and extensions by standard mode. Symbols/config: `CXX03`, `CXX17`, `C99` expectations. Deps/integration: frontend option/feature introspection JSON. Risks/study: feature-vs-extension booleans are easy to drift.
