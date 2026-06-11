# Research: sources/llvm-project/clang/test/Sema/pointer-subtraction.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pointer-subtraction.cpp`
- Purpose: C++ version of null-pointer subtraction warnings.
- Key difference: null-null subtraction is valid in C++, while mixed null/non-null subtraction only “may” have UB.
- Integration/risk/study: good paired study with the C file to understand language-mode divergence.
