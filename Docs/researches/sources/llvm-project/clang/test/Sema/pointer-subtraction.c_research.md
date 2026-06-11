# Research: sources/llvm-project/clang/test/Sema/pointer-subtraction.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pointer-subtraction.c`
- Purpose: tests warnings for subtracting null pointers in C, including suppression in system headers unless `-Wsystem-headers`.
- Key symbols: `SYSTEM_MACRO(f)` from included header `pointer-subtraction.h`.
- Integration/risk/study: warning policy differs from C++ here: C treats even null-null subtraction as UB warning.
