# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-vaarg.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-vaarg.c`
Purpose: Regression coverage for va_arg handling of empty records and records with ignored empty members on x86_64. Important symbols/config: `empty_record_test`, struct `s1`, function `f`; checks `__va_list_tag` offsets, register-vs-memory branching, and memcpy/coercion. Dependencies/integration: generated `CHECK` assertions inspect full frontend va_arg lowering. Risks/study notes: shows how empty members disappear from ABI while still affecting source-level types.
