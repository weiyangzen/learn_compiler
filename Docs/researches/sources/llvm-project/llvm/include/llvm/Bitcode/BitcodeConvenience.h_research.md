# Research: sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeConvenience.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeConvenience.h`
- Purpose: template DSL over LLVM bitstream APIs for declaring abbreviations and emitting/reading fixed-layout records more declaratively.
- Key symbols: field types `BCLiteral`, `BCFixed`, `BCVBR`, `BCChar6`, `BCBlob`, `BCArray`; machinery in `detail::BCRecordCoding`; public layouts `BCGenericRecordLayout`, `BCRecordLayout`, and `BCBlockRAII`.
- Integration/risk/study: compile-time checks enforce record shape rules like “blob/array only last”; debug assertions validate field widths and literals; this layer wraps `BitstreamWriter` but does not abstract bitcode semantics.
