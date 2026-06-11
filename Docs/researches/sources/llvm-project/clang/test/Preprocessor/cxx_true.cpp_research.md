# Research: sources/llvm-project/clang/test/Preprocessor/cxx_true.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/cxx_true.cpp`
Purpose: shows `true`/`false` are preprocessor constants in C++ but not C. Important symbols/configuration: dual `-x c++` and `-x c` runs with `#if true` and `#if false`. Dependencies: language-mode-specific keyword availability in PP expressions. Integration role: keeps C/C++ divergence intentional. Risks: low. Study notes: also verifies `-Wundef` stays quiet in the C++ case.
