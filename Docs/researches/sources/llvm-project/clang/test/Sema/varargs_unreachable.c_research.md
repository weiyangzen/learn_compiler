# Research: sources/llvm-project/clang/test/Sema/varargs_unreachable.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/varargs_unreachable.c`
- Purpose: ensures no bogus warning is emitted for undefined-behavior-like `va_arg` type patterns when hidden in unreachable macro branches.
- Important symbols/configuration: macro `VA_ARG_RDAR12322000` selects one of two `__builtin_va_arg` spellings by `sizeof(TYPE)`.
- Dependencies/integration: Darwin x86_64, expected no diagnostics.
- Risks/study notes: tests semantic suppression in dead/unselected code paths inside macros.
