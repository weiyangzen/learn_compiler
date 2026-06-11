# Research: sources/llvm-project/clang/test/Sema/varargs-x86-32.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/varargs-x86-32.c`
- Purpose: validates that MS-specific varargs builtin is unavailable on x86-32.
- Important symbols/configuration: `foo` calling `__builtin_ms_va_start((void *)0, a);`.
- Dependencies/integration: i386 Darwin triple.
- Risks/study notes: pure target-support diagnostic.
