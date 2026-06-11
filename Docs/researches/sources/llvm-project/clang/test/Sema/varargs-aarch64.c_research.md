# Research: sources/llvm-project/clang/test/Sema/varargs-aarch64.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/varargs-aarch64.c`
- Purpose: verifies ABI-specific mismatch diagnostics for `va_start` builtins on AArch64.
- Important symbols/configuration: System V function `f1` misuses `__builtin_ms_va_start`; `ms_abi` function `f2` misuses `__builtin_va_start`.
- Dependencies/integration: AArch64 Linux triple.
- Risks/study notes: about ABI-flavored builtin selection, not varargs semantics in general.
