# Research: sources/llvm-project/clang/lib/Tooling/Transformer/Parsing.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/Parsing.cpp`
- Purpose: parses textual `RangeSelector` expressions used by the Transformer subsystem.
- Important symbols: `ParseState`, `ParseProgress`, `ParseError`, selector registries `getUnaryStringSelectors()`, `getUnaryRangeSelectors()`, `getBinaryStringSelectors()`, `getBinaryRangeSelectors()`, and parser helpers `parseChar()`, `parseId()`, `parseStringId()`, `parseSingle()`, `parsePair()`, `parseRangeSelectorImpl()`, `parseRangeSelector()`.
- Dependencies: `RangeSelector` API functions like `name`, `node`, `before`, `after`, `between`, `merge`, etc.; LLVM `StringMap`, `Expected`, and `ErrorInfo`.
- Integration: converts a small DSL string into a composed `RangeSelector` object for transformer rules.
- Grammar shape: identifiers name operators; string arguments are quoted but unescaped; operators are either unary or binary over string ids or nested selectors.
- Risks: parser is hand-written and intentionally separate from the AST matcher parser; strings do not support escaping; unknown operator names and any trailing junk are hard errors with position/excerpt reporting.
- Study notes: this is a compact recursive-descent parser. The registry maps are the effective language definition for supported selector operators.
