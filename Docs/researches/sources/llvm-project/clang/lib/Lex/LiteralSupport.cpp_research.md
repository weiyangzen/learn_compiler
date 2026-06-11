# Research: sources/llvm-project/clang/lib/Lex/LiteralSupport.cpp

Source group: `group-004946-63679145df70`
Grouped report: `Docs/researches/groups/group-004946-63679145df70_research.md`

## `sources/llvm-project/clang/lib/Lex/LiteralSupport.cpp`
- **Purpose:** Semantic parsing and evaluation support for literals after lexing: numeric literals, char literals, string literals, escape sequences, UCN expansion, and suffix validation.
- **Important symbols / configuration:**
  - Width/prefix helpers: `getCharWidth`, `getEncodingPrefixLen`.
  - Diagnostic helpers: `MakeCharSourceRange`, local `Diag`.
  - Escape parsing: `ProcessCharEscape`, `ProcessUCNEscape`, `ProcessNumericUCNEscape`, `ProcessNamedUCNEscape`, `EncodeUCNEscape`, `MeasureUCNEscape`.
  - UCN expansion utilities: `appendCodePoint`, `expandUCNs`.
  - Numeric parser core: `NumericLiteralParser` constructor, `ParseNumberStartingWithZero`, `ParseDecimalOrOctalCommon`, `checkSeparator`, `GetIntegerValue`, `GetFloatValue`, `GetFixedPointValue`, `isValidUDSuffix`.
  - Char parser: `CharLiteralParser` parses spelling, UCN/escape content, multichar handling, target-width checks, and final packed value.
  - String parser: `StringLiteralParser::init`, `CopyStringFragment`, `DiagnoseLexingError`, `getOffsetOfStringByte`, `isValidUDSuffix`.
- **Dependencies visible here:**
  - `Lexer` for spelling extraction, token-character offset mapping, and delimited/named escape diagnostics.
  - `TargetInfo` drives character widths and target-specific literal interpretation.
  - LLVM numeric/Unicode machinery: `APInt`, `APFloat`, UTF conversion, Unicode name lookup / fuzzy matching.
  - `Preprocessor` and diagnostics for reporting language-mode and encoding issues.
- **Integration role:**
  - Consumes already-lexed token spellings and turns them into structured literal values or normalized byte buffers for later semantic analysis.
  - Encodes language-mode rules that the lexer intentionally does not fully decide: suffix legality, fixed-point vs floating-point classification, concatenation legality, Pascal strings, UDL consistency, and target-width overflow behavior.
- **Risks / tricky areas:**
  - Parsing is intentionally split between lexer and literal parser; bugs often arise at the boundary, especially with cleaned spellings, UCNs, raw strings, and UDL suffixes.
  - Numeric suffix parsing is dense and feature-gated (`FixedPoint`, Microsoft integer widths, `_BitInt`/`wb`, C++14/C23 binary literals, hex floats).
  - Escape handling mixes standards, extensions, and evaluated vs unevaluated-string behavior.
  - String concatenation logic must preserve prefix/suffix legality across multiple tokens; errors here are cross-token, not local.
  - Character-literal behavior is target-dependent and sometimes intentionally GCC-compatible rather than purely abstract-standard.
- **Study notes:**
  - For numbers, start at `NumericLiteralParser` ctor, then branch into `ParseNumberStartingWithZero` and suffix scan.
  - For strings/chars, distinguish three layers: spelling cleanup (`Lexer::getSpelling`), escape/UCN decoding, then width-specific storage.
  - `isValidUDSuffix` is shared policy between numeric and string parsing; it is central to deciding whether trailing text is a UDL or an invalid suffix.
  - `CopyStringFragment` and `getOffsetOfStringByte` are useful anchor points for diagnostics that must map decoded content back to source bytes.
