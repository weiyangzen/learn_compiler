# Research: sources/llvm-project/clang/lib/Format/FormatToken.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/FormatToken.h`
Purpose: defines clang-format’s core token abstraction. `FormatToken` wraps clang lexer `Token` with formatting metadata, semantic token type, linkage to neighboring tokens, bracket pairing, macro-expansion context, and per-pass decisions.

Important symbols/configuration:
- `TokenType` / `LIST_TOKEN_TYPES`: large semantic classification layer above lexer tokens, spanning C++, ObjC, JS/TS, C#, Verilog, TableGen, macros, and formatter-internal states.
- `MacroRole`, `MacroExpansion`: encode whether a token came from expanded args, unexpanded args, or hidden macro body text; preserves expansion stack and boundaries.
- `FormatToken`: owns whitespace/newline stats, split/indent decisions, fake parens, `MatchingParen`, child lines, and helpers like `opensScope()`, `isPossibleMacro()`, `isFunctionLikeKeyword()`.
- `TokenRole` and `CommaSeparatedList`: extension points for list-specific formatting behavior.
- `AdditionalKeywords`: manually interns context-sensitive / non-C++ keywords for JS, C#, Verilog, TableGen, Qt, Proto, pragmas, etc., and exposes classification helpers.

Dependencies:
- clang lexer/token infrastructure (`IdentifierTable`, `TokenKinds`, `Lexer`, precedence APIs).
- `FormatStyle` for language-sensitive behavior.
- LLVM containers (`SmallVector`, `StringRef`, `unordered_set` via std for keyword sets).

Integration role:
- Central data model used by lexer, annotator, unwrapped-line parser, whitespace manager, macro expander/reconstructor, and fixer passes.
- `AdditionalKeywords` bridges gaps where clang’s lexer does not model target-language keywords the way the formatter needs.

Risks:
- Many bitfields and semantic states are mutable across passes; ordering matters.
- `setType`/`setFinalizedType` interaction with `MacroCtx` can silently ignore reassignment for unexpanded macro args.
- `AdditionalKeywords` is large and manually curated; drift against language evolution is plausible.
- Heuristic helpers like `isPossibleMacro`, `isCppStructuredBinding`, JS/C#/Verilog classifiers can misclassify edge syntax.

Study notes:
- Read this file as the formatter’s semantic token schema.
- `TypeIsFinalized`, `FakeLParens`, `MacroParent`, and `Children` are especially important for downstream formatting behavior.
