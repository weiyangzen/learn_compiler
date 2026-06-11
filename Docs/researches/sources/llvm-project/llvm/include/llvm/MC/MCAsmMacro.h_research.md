# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmMacro.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmMacro.h`
Purpose: core token and macro data structures for the assembler macro system. Important symbols: `AsmToken` and its `TokenKind`, location/value helpers, `MCAsmMacroParameter`, and `MCAsmMacro` with body/params/locals/function-like flag/count. Dependencies: `APInt`, `StringRef`, debug/dump support, `SMLoc`. Integration role: parser/expander can store tokenized macro arguments and bodies without tying representation to a specific parser implementation. Risks/study notes: integer payload is always present in tokens, which increases token size; `StringRef` token text points into source buffers, so lifetime depends on the source manager.
