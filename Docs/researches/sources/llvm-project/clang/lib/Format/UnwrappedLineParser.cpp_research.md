# Research: sources/llvm-project/clang/lib/Format/UnwrappedLineParser.cpp

Source group: `group-004913-4aa1b15abea7`
Grouped report: `Docs/researches/groups/group-004913-4aa1b15abea7_research.md`

## `sources/llvm-project/clang/lib/Format/UnwrappedLineParser.cpp`

This is the largest structural parser in the subset: it turns a token stream into `UnwrappedLine`s, classifies many brace/token roles early, manages nested child blocks, handles language-specific constructs, and performs macro-expansion-aware reconstruction.

Purpose and architecture:
- `parse()` drives full-file parsing, supports repeated passes across PP branch combinations, emits expanded lines first when macro expansion produced alternate structure, then emits normal lines.
- `parseFile()`, `parseLevel()`, and `parseStructuralElement()` are the main recursive descent backbone.
- `addUnwrappedLine()` is the key sink: it stores completed lines, manages Whitesmiths adjustments, flushes PP directives, and reconstructs unexpanded macro-call lines from expanded structure.

Important symbols/features:
- RAII helpers: `ScopedDeclarationState`, `ScopedLineState`, `CompoundStatementIndenter`, `ScopedTokenPosition`.
- Brace and block classification: `calculateBraceTypes()`, `parseBlock()`, `tryToParseBracedList()`, `parseChildBlock()`, `parseParens()`, `parseSquare()`.
- Language-specific parsing branches cover C/C++, Objective-C, Java, JavaScript/TypeScript, C#, Verilog, Proto, TableGen.
- Control-flow handling: `parseIfThenElse()`, `parseForOrWhileLoop()`, `parseDoWhile()`, `parseSwitch()`, `parseTryCatch()`, `parseCaseLabel()`, `parseLabel()`.
- C++20 constraints support is explicit: `parseRequires()`, `parseRequiresClause()`, `parseRequiresExpression()`, `parseConstraintExpression()`.
- Macro-aware token stream rewriting lives in `readToken()` and `parseMacroCall()`, using `Macros.expand(...)`, `Unexpanded`, `ExpandedLines`, and reconstruction state.

Dependencies visible here include `FormatToken`, `FormatTokenSource`, `Macros`, `TokenAnnotator`, Clang token kinds, LLVM ADT/support utilities, and regex/comment policy via `Style.CommentPragmas`. This file is deeply coupled to `FormatStyle` options.

Integration role:
- Produces `UnwrappedLine`s consumed by `AnnotatedLine`/`TokenAnnotator`.
- Encodes many formatting-relevant token types early (`TT_ControlStatementLBrace`, `TT_NamespaceLBrace`, `TT_FunctionLBrace`, `TT_CaseLabelColon`, etc.), so later stages depend on parser classification being correct.
- Preprocessor/include-guard logic alters indentation and even reruns parsing across conditional-compilation branch combinations.

Risks/study notes:
- It mixes structural parsing, style heuristics, token reclassification, macro expansion, and language dialect handling in one unit; local changes can have wide cross-language impact.
- Many decisions are heuristic rather than grammar-complete (`requires` disambiguation, braced-list vs block detection, JS ASI, macro call identification).
- Optional-brace/removal/insertion logic mutates token relationships (`MatchingParen`, `Optional`, `BraceCount`) and depends on later passes respecting those marks.
- PP handling is nontrivial: include guard detection, branch enumeration, PP indentation levels, unreachable branch skipping, and macro-body parsing all interact.
- Good study path: `parse()` -> `parseFile()` -> `parseLevel()` -> `parseStructuralElement()` -> `parseBlock()/addUnwrappedLine()`, then separately trace macro expansion and `requires` parsing.
