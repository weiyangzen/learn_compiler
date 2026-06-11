# Research: sources/llvm-project/clang/test/Sema/ms-keyword-system-header.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms-keyword-system-header.c`
- Purpose: checks MS keyword compatibility suppression inside system headers.
- Key config: runs vary `-isystem` versus `-I`, `-DMS`, `-DNOT_SYSTEM`; includes `ms-keyword-system-header.h`.
- Integration/risk/study: exercises lexer/parser keywordization policy by header kind; `__uptr` is the key identifier/keyword conflict.
