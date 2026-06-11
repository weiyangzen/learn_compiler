# Research: sources/llvm-project/clang/test/Sema/varargs-x86-64.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/varargs-x86-64.c`
- Purpose: extensive Win64-vs-System V varargs builtin diagnostics on x86_64.
- Important symbols/configuration: `f1`, `f2`, `g1..g10`, enum `E`, and various `ms_abi` functions cover fixed-arg misuse, wrong last parameter, promotable-type warnings, and invalid `va_arg` forms.
- Dependencies/integration: Darwin x86_64 triple; uses both `__builtin_va_list` and `__builtin_ms_va_list`.
- Risks/study notes: this is the main x86_64 ABI-specific varargs negative test suite.
