# Research: sources/llvm-project/clang/test/Misc/inline-asm-clobber-warning.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/inline-asm-clobber-warning.c`
- Purpose/integration: ensures inline-asm reserved-register clobber warnings point to the C source location, not generic `<inline asm>`.
- Risks/study notes: backend-originated warning with frontend source mapping; important for actionable diagnostics.
