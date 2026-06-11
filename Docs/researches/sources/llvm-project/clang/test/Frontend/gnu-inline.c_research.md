# Research: sources/llvm-project/clang/test/Frontend/gnu-inline.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/gnu-inline.c`
Purpose: verifies which predefined macro (`__GNUC_GNU_INLINE__` vs `__GNUC_STDC_INLINE__`) appears under C89, C99, GNU89-inline mode, and C++. It also confirms `-fgnu89-inline` is rejected in C++/Objective-C++, so the study focus is language-mode-dependent macro and option behavior.
