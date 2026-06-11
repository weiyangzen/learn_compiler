# Research: sources/llvm-project/clang/test/Sema/varargs-win64.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/varargs-win64.c`
- Purpose: Win64-side counterpart checking SysV ABI functions reject normal `va_start`.
- Important symbols/configuration: `foo` marked `sysv_abi` then calling `__builtin_va_start`.
- Dependencies/integration: Win32 and UEFI x86_64 triples.
- Risks/study notes: small ABI gatekeeping test.
