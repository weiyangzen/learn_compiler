# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeLineNumber.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeLineNumber.h`
Purpose: concrete native implementation of `IPDBLineNumber`. Important symbols: stored `NativeSession` reference, `codeview::LineInfo`, explicit section/offset/length/source-file/compiland IDs, and standard line/address getters. Dependencies/integration: produced by native line-number queries and enumerators. Risks/study notes: this is a value object with copied line metadata, so it is less lifetime-sensitive than many other native wrappers.
