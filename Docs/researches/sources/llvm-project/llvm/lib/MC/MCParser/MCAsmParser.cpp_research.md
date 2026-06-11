# Research: sources/llvm-project/llvm/lib/MC/MCParser/MCAsmParser.cpp

Source group: `group-006360-92f8738edeee`
Grouped report: `Docs/researches/groups/group-006360-92f8738edeee_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/MCAsmParser.cpp`
- Purpose: core implementation of shared `MCAsmParser` utilities: parser construction, target parser hookup, token/EOL helpers, generic error accumulation, repeated-item parsing, and simple symbol/expression helpers.
- Important symbols/configuration: global CLI option `AsmMacroMaxNestingDepth`; constructor storing `MCContext`, `MCStreamer`, `SourceMgr`, `MCAsmInfo`; helpers like `parseEOL`, `parseToken`, `parseIntToken`, `parseOptionalToken`, `check`, `TokError`, `Error`, `addErrorSuffix`, `parseMany`, `parseGNUAttribute`, and `parseSymbol`.
- Dependencies: `MCContext`, `MCStreamer`, `SourceMgr`, `MCAsmInfo`, `AsmLexer`, `MCTargetAsmParser`, `MCParsedAsmOperand`, command-line/debug support, and pending-error storage defined in the class interface.
- Integration role: this is shared parser infrastructure used by all target/object-format extensions; it centralizes token consumption conventions and the “pending errors” model that later layers query via `hasPendingError()`.
- Risks/edge cases: `Error` queues diagnostics instead of immediately aborting, so callers must respect pending-error state; `addErrorSuffix` mutates all queued errors; `parseGNUAttribute` looks suspicious in the visible code because it reuses the original `Tok` after lexing, so it is worth validating in full context.
- Study notes: this file is foundational for understanding parser control flow and diagnostics; downstream extensions largely build on `TokError`, `parseToken`, `parseSymbol`, and `parseEOL`.
