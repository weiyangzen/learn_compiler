# Research: sources/llvm-project/clang/test/Misc/cc1as-output-asm-variant.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/cc1as-output-asm-variant.c`
- Purpose/integration: verifies `--output-asm-variant=1` switches emitted syntax from AT&T to Intel for x86 assembly printing.
- Risks/study notes: very stable interface between assembler printer and user-facing syntax selection.
