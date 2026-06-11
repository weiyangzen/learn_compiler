# Research: sources/llvm-project/clang/test/Sema/invalid-struct-init.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/invalid-struct-init.c`
Purpose: malformed Zend-like struct definition and initializer regression that should diagnose cleanly rather than crash. Important symbols/config: `_efree((p));` inside struct body, nested function array initializer missing braces, and large aggregate initializer `pcre_module_entry`; integration role is parser recovery across invalid struct/member syntax and later init parsing; risk/study note: expected unmatched-brace diagnostic is deliberate.
