# Research: sources/llvm-project/clang/test/Sema/va_arg_x86_64.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/va_arg_x86_64.c`
- Purpose: positive regression cases for `__builtin_va_arg` usage on x86_64.
- Important symbols/configuration: `foo` returns `char*` via `va_arg`; `f` passes `__builtin_va_arg(v, int)` as a function argument.
- Dependencies/integration: FreeBSD x86_64 triple, expected no diagnostics.
- Risks/study notes: complements the many negative varargs tests with a narrow success-path check.
