# Research: sources/llvm-project/llvm/lib/MC/MCParser/MCAsmParserExtension.cpp

Source group: `group-006360-92f8738edeee`
Grouped report: `Docs/researches/groups/group-006360-92f8738edeee_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/MCAsmParserExtension.cpp`
- Purpose: shared base implementation for parser extensions, currently providing initialization, generic `.cg_profile` parsing, and ELF-style `unique` ID parsing support.
- Important symbols/configuration: `MCAsmParserExtension::Initialize`, `parseDirectiveCGProfile`, `maybeParseUniqueID`.
- Dependencies: `MCAsmParser`, `MCContext`, `MCExpr`/`MCSymbolRefExpr`, `AsmLexer`, `MCStreamer`, and integer range helper `isUInt<32>`.
- Integration role: reusable logic consumed by multiple format parsers; e.g. Darwin/ELF delegate `.cg_profile` handling to this base, and ELF uses `maybeParseUniqueID` inside `.section` parsing.
- Risks/edge cases: `parseDirectiveCGProfile` constructs symbol refs directly from parsed identifiers without extra semantic validation here; `maybeParseUniqueID` is strict about syntax (` , unique , <abs expr>`) and rejects negative, oversized, or all-ones values.
- Study notes: good example of what LLVM factors into the extension base when syntax is format-agnostic but still assembler-directive-specific.
