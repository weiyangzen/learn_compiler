# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-va-list.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-va-list.c`
- Purpose: ensures `__builtin_va_list` participates correctly in indirect-call CFI type metadata on AArch64.
- Important symbols/configuration: single function `f(__builtin_va_list l)`.
- Dependencies/integration: checks both specific and generalized `!type` metadata strings for `St9__va_list`.
- Risks/study notes: narrow ABI-encoding test; useful because `va_list` is target-specific and easy to mis-encode.
