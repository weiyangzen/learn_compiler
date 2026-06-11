# Research: sources/llvm-project/llvm/lib/MC/MCParser/LFIAsmParser.cpp

Source group: `group-006360-92f8738edeee`
Grouped report: `Docs/researches/groups/group-006360-92f8738edeee_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/LFIAsmParser.cpp`
- Purpose: parser extension for LFI rewrite control directives, allowing assembly source to toggle an `MCLFIRewriter`.
- Important symbols/configuration: `LFIAsmParser`, stored `MCLFIRewriter *Rewriter`, handlers for `.lfi_rewrite_disable` and `.lfi_rewrite_enable`, and factory `createLFIAsmParser(MCLFIRewriter *)`.
- Dependencies: `MCLFIRewriter`, `MCAsmParserExtension`, parser/lexer helpers such as `checkForValidSection`, `AsmToken::EndOfStatement`, and `Lex()`.
- Integration role: exposes source-level toggles that affect a rewriter object rather than directly emitting streamer records; validates that directives appear in a valid section before calling `Rewriter->disable()` / `enable()`.
- Risks/edge cases: assumes `Rewriter` is non-null; directives reject any operands and are section-context-sensitive.
- Study notes: small but important example of parser extensions being used for transformation/rewrite control, not just object-format directives.
