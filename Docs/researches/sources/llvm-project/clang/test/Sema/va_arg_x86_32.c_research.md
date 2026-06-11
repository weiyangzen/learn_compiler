# Research: sources/llvm-project/clang/test/Sema/va_arg_x86_32.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/va_arg_x86_32.c`
- Purpose: validates bad `__builtin_va_arg` first-argument forms on 32-bit x86.
- Important symbols/configuration: use with `(char*)0` and compound literal `(void*){0}`.
- Dependencies/integration: i686 Linux triple.
- Risks/study notes: distinguishes assignability failure from wrong-first-argument-type failure.
