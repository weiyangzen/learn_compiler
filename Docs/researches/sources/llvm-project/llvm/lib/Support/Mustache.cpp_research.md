# Research: sources/llvm-project/llvm/lib/Support/Mustache.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/Mustache.cpp`
- Purpose: full Mustache-style template engine with tokenization, AST construction, rendering, partials, lambdas, indentation, and escaping.
- Important symbols: `Token`, `ASTNode`, `Parser`, `Template`, `MustacheOutputStream`, `EscapeStringStream`, `AddIndentationStringStream`, `tokenize()`, `findContext()`, `renderSectionLambdas()`.
- Dependencies/integration: built on `llvm::json`, arena allocation inside `MustacheContext`, `raw_ostream`, and debug tracing. This is a reusable text generation subsystem.
- Risks/study notes: default escaping is HTML entity escaping. Standalone-tag whitespace cleanup is heuristic/token-based. Lambda/partial lookup uses the first accessor component, so nested accessor behavior differs from plain context lookup.
