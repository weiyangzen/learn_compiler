# Research: sources/llvm-project/clang/test/Misc/caret-diags-scratch-buffer.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/caret-diags-scratch-buffer.c`
- Purpose/integration: regression that scratch-buffer caret diagnostics do not leak preceding token text during macro pasting.
- Risks/study notes: protects diagnostic source extraction around temporary lexer buffers.
