# Research: sources/llvm-project/llvm/include/llvm/AsmParser/LLParser.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/AsmParser/LLParser.h`
- Purpose: central declaration for the `.ll` text parser; owns lexer state, module/index targets, forward-reference tables, and the full parse surface for module, summary-index, type, metadata, function, and instruction grammar.
- Important symbols: `ValID` is the parser’s untyped value reference carrier for locals/globals, literals, constants, inline asm, and struct constants; `LLParser` exposes `Run`, `parseStandaloneConstantValue`, `parseTypeAtBeginning`, and `parseDIExpressionBodyAtBeginning`; nested `PerFunctionState` tracks per-function numbered values, forward refs, and basic blocks.
- Configuration/state: dual lexers (`OPLex`, `Lex`) suggest parsing decisions depend on opaque-pointer handling; `UpgradeDebugInfo`, `SeenNewDbgInfoFormat`, and `SeenOldDbgInfoFormat` gate debug-info upgrade/validation behavior; optional `SlotMapping` and `AsmParserContext` preserve naming/source-location context across parses.
- Dependencies: tightly coupled to LLVM IR classes (`Module`, `Function`, `Instruction`, `Metadata`, `Type`, `Attributes`, `ModuleSummaryIndex`) plus `LLLexer`, `NumberedValues`, and `AsmParserContext`.
- Integration role: this is the internal engine behind the public APIs declared in `Parser.h`; it also doubles as a summary-index parser, not just a module parser.
- Risks: extremely stateful header with many forward-reference maps and manual resolution paths; correctness depends on end-of-module/index validation and `PerFunctionState` cleanup; debug metadata handling is explicitly special-cased (`TempDIAssignIDAttachments`), which is a likely maintenance hotspot.
- Study notes: read this as a grammar map. The method groups reveal the supported language surface: top-level entities, summary index, types, constants/metadata, function headers/bodies, then per-instruction parsers.
