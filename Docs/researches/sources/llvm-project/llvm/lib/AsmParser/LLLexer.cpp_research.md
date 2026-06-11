# Research: sources/llvm-project/llvm/lib/AsmParser/LLLexer.cpp

Source group: `group-006263-967d2b541f9c`
Grouped report: `Docs/researches/groups/group-006263-967d2b541f9c_research.md`

## `sources/llvm-project/llvm/lib/AsmParser/LLLexer.cpp`
- Purpose: implements the hand-written lexer for LLVM `.ll` textual IR, converting a character stream into `lltok::Kind` tokens plus typed payloads (`StrVal`, `UIntVal`, `TyVal`, `APSIntVal`, `APFloatVal`).
- Important symbols and behavior:
  - Diagnostics: `Error` records only same-or-higher-priority messages, preserving lexer errors over later parser errors; `Warning` prints directly through `SourceMgr`.
  - Numeric helpers: `atoull`, `HexIntToVal`, `HexToIntPair`, `FP80HexToIntPair` parse decimal/hex forms with overflow checks and targeted error text.
  - String/name handling: `UnEscapeLexed`, `ReadString`, `ReadVarName`, `LexVar`, `LexQuote`, `LexDollar`, `LexExclaim` handle escaped names, metadata names, quoted strings, COMDAT names, and label forms.
  - Main dispatcher: `LexToken` skips whitespace/comments and routes by leading character to token-specific lexers.
  - Identifier classification: `LexIdentifier` multiplexes labels, integer/byte types, a very large keyword table, LLVM types, instructions, DWARF/debug tokens, summary-index keywords, and special hex literal forms.
  - Numeric literal classification: `LexDigitOrNegative`, `LexPositive`, `Lex0x`, `LexFloatStr` distinguish integers, labels, decimal floats, hex floats, IEEE bit-pattern constants, and special `inf`/`nan` spellings.
- Dependencies:
  - LLVM support/data types: `StringRef`, `Twine`, `APInt`, `APSInt`, `APFloat`, `all_of`, `hexDigitValue`.
  - LLVM IR types/instructions: `IntegerType`, `ByteType`, `PointerType`, `Instruction`, `Type`.
  - Diagnostics/context: `SourceMgr`, `SMDiagnostic`, `LLVMContext`.
  - Token definitions and lexer interface come from `llvm/AsmParser/LLLexer.h`; attribute keywords are extended via `llvm/IR/Attributes.inc`.
- Integration role: this is the front edge of textual IR parsing. It normalizes raw source into parser-consumable tokens and semantic payloads, and it embeds grammar knowledge for IR syntax, attribute names, calling conventions, debug records, and summary-index constructs.
- Risks:
  - The lexer is heavily pointer-based (`CurPtr`, `TokStart`) with frequent rewinds; subtle off-by-one or malformed-token paths can be fragile.
  - The enormous manual keyword list must stay synchronized with parser expectations, IR feature additions, and token enums.
  - Many token classes are distinguished by local spelling heuristics (`i`/`b` type widths, `cc1234`, `[usf]0x...`), so grammar evolution can easily create ambiguities or maintenance debt.
  - Comment handling is simple C-style/non-nested scanning; malformed input relies on targeted recovery rather than structural robustness.
- Study notes:
  - Best reading path is `LexToken` first, then `LexIdentifier`, then the numeric/string helpers.
  - Track which payload field each token kind sets; parser behavior will depend on that contract.
  - The macro blocks (`KEYWORD`, `TYPEKEYWORD`, `INSTKEYWORD`, `DWKEYWORD`) are the compact map from textual IR spelling to parser token space.
