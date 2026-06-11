# Research: sources/llvm-project/clang/test/Sema/ms-wchar.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms-wchar.c`
- Purpose: validates MS extension `__wchar_t` when ordinary `wchar_t` is unavailable.
- Key symbols: undeclared `wchar_t f(void)`, distinct-type redeclaration of `g`, invalid wide-string initialization of `__wchar_t[]`.
- Integration/risk/study: covers both name injection and type distinction; useful when studying Win32 compatibility without `-fwchar`.
