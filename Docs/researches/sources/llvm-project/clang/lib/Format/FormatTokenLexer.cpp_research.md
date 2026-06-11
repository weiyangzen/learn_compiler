# Research: sources/llvm-project/clang/lib/Format/FormatTokenLexer.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/FormatTokenLexer.cpp`
Purpose: implements tokenization from source text into `FormatToken` stream, with formatter-specific postprocessing and language-specific token repair/merging.

Important symbols/configuration:
- `FormatTokenLexer::lex()`: main loop; handles format-on/off regions, language-specific postprocessing, token merging, and line starts.
- Merge helpers: `tryMergePreviousTokens`, `tryMergeNSStringLiteral`, `tryMergeJSPrivateIdentifier`, `tryMergeCSharpStringLiteral`, `tryMergeForEach`, `tryMergeLessLess`, `tryMergeGreaterGreater`, `tryMergeUserDefinedLiteral`, `tryMerge_TMacro`, `tryMergeConflictMarkers`.
- Language-special parsers: `tryParseJSRegexLiteral`, `handleTemplateStrings`, `handleCSharpVerbatimAndInterpolatedStrings`, `handleTableGenMultilineString`, `handleTableGenNumericLikeIdentifier`, `tryParsePythonComment`, `tryParseJavaTextBlock`.
- Verilog-specific raw lexing: `readVerilogProtected`, `readRawTokenVerilogSpecific`.
- `countLeadingWhitespace` and `truncateToken` preserve formatting-relevant whitespace structure.

Dependencies:
- `FormatToken`, `FormatStyle`, `AdditionalKeywords`.
- clang `Lexer`, `SourceManager`, `CharInfo`, `SourceLocation`.
- `llvm::Regex` for one-line format-off and macro block regexes.

Integration role:
- Produces the token stream that later passes annotate and format.
- Encodes style-configured macro/type/template-name knowledge at lex time.
- Normalizes syntax that clang lexer does not natively expose in formatter-friendly form.

Risks:
- Heavy heuristic branching by language; subtle regressions can be cross-language.
- Manual buffer scanning plus `resetLexer()` is correctness-sensitive around offsets.
- Token merging depends on no-whitespace checks; edge whitespace can change semantics.
- Protected Verilog blocks and template strings deliberately bypass deeper parsing, limiting downstream insight.

Study notes:
- The file is effectively a second-stage lexer over clang raw tokens.
- Follow `getNextToken()` first, then `tryMergePreviousTokens()`, then per-language handlers.
