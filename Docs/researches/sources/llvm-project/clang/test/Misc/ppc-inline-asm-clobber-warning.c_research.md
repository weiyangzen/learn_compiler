# Research: sources/llvm-project/clang/test/Misc/ppc-inline-asm-clobber-warning.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/ppc-inline-asm-clobber-warning.c`
- Purpose/integration: PowerPC counterpart to the ARM clobber warning test, covering `r1`, numeric register `1`, and `sp` aliases.
- Risks/study notes: ensures alias normalization in diagnostics and proper source-location reporting.
