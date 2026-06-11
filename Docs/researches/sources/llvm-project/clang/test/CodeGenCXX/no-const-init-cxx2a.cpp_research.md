# Research: sources/llvm-project/clang/test/CodeGenCXX/no-const-init-cxx2a.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-const-init-cxx2a.cpp`
Purpose: verifies some C++20 globals involving `new int` and reference members cannot be constant-initialized and therefore need runtime init functions. Key symbols are `p`, `d`, and `g`. Dependencies/integration: C++20 constant initialization rules. Risks/study notes: the presence of exactly two `__cxx_global_var_init` functions is the observed outcome.
