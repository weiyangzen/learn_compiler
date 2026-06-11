# Research: sources/llvm-project/clang/test/Misc/no-warn-in-system-macro.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/no-warn-in-system-macro.c`
- Purpose/integration: ensures warnings (`-Wdouble-promotion`) are suppressed when originating from macros in a system header, even when invoked from user code.
- Risks/study notes: depends on `-isystem` include classification; useful for warning-origin policy.
