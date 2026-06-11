# Research: sources/llvm-project/clang/test/Driver/arm64-markbti.S

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm64-markbti.S`
Purpose: checks `-mmark-bti-property` emission of `.note.gnu.property` BTI metadata on AArch64 ELF and warns when a note is already present. Dependencies are `%clang` and `llvm-readobj`; study note: integrates assembler source contents with driver-controlled note synthesis.
