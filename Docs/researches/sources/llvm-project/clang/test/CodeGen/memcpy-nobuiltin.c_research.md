# Research: sources/llvm-project/clang/test/CodeGen/memcpy-nobuiltin.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcpy-nobuiltin.c`
Purpose: checks how local inline `memcpy` definitions interact with builtin lowering and overflow diagnostics. Key symbols/config: inclusion of `memcpy-nobuiltin.inc`, modes `WITH_DECL` and `WITH_SELF_REFERENCE_DECL`, expected absence/presence of `@llvm.memcpy`, and an always-overflow warning on fixed buffer copy; integration role is combined CodeGen and semantic-diagnostic coverage; risk/study note is self-referential inline definitions are expected to produce `memcpy.inline` instead of recursive raw calls.
