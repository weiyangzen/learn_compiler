# Research: sources/llvm-project/clang/lib/Parse/ParseOpenACC.cpp

Source group: `group-004954-f970af5bddbd`
Grouped report: `Docs/researches/groups/group-004954-f970af5bddbd_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseOpenACC.cpp`

Purpose: implements parsing for `#pragma acc` directives and clauses, including directive-kind decoding, clause parsing, argument parsing, and associated statement/decl handoff to `SemaOpenACC`.

- Important entry points:
  - `ParseOpenACCDirective` parses the full pragma annotation after `annot_pragma_openacc`, including directive kind, optional directive-specific parens, clause list, and end annotation.
  - `ParseOpenACCDirectiveDecl` and `ParseOpenACCDirectiveStmt` attach parsed directives to declarations or statements.
  - `ParseOpenACCClauseList`, `ParseOpenACCClause`, `ParseOpenACCClauseParams` implement clause parsing and recovery.
- Important symbols/configuration:
  - Local enum `OpenACCDirectiveKindEx` extends directive decoding to partial multi-token forms (`enter`, `exit`) before canonicalizing to `OpenACCDirectiveKind`.
  - Helper decoders map tokens to enums: `getOpenACCDirectiveKind`, `getOpenACCClauseKind`, `getOpenACCAtomicKind`, `getOpenACCDefaultClauseKind`.
  - `OpenACCSpecialTokenKind` and `tryParseAndConsumeSpecialTokenKind` handle tagged mini-syntax like `devnum:`, `queues:`, `force:`, `readonly:`, `static:`, `num:`, `length:`, `dim:`.
  - Clause paren policy is centralized in `getClauseParensKind`; many parse branches depend on whether parens are required, optional, or forbidden.
  - Scope behavior for associated statements is centralized in `doesDirectiveHaveAssociatedStmt` and `getOpenACCScopeFlags`.
- Dependencies:
  - Uses `SemaOpenACC` via `Actions.OpenACC()` for semantic validation/building of directives, clauses, vars, integer expressions, routine names, and associated statements.
  - Relies on parser primitives such as `BalancedDelimiterTracker`, `ParseStatement`, `ParseAssignmentExpression`, `ParseConstantExpression`, `ParseCXXIdExpression`, tentative parsing, and annotation tokens.
  - Uses OpenACC AST/kind enums from `clang/AST/OpenACCClause.h` and `clang/Basic/OpenACCKinds.h`.
- Integration role:
  - Acts as the parser-side normalization layer from raw pragma token spellings into structured `OpenACCDirectiveParseInfo` and `OpenACCParsedClause` objects.
  - Separates directive parsing from semantic legality checks; parser mostly shapes syntax and preserves locations/arguments for `Sema`.
  - Supports both decl and stmt contexts, with special handling for `routine` because it can bind to following declarations or statements.
- Risks / tricky areas:
  - Multi-token directives and optional clause syntax are ambiguity-heavy: `enter data`, `parallel loop`, atomic subkinds, optional-paren clauses, and tagged clause arguments.
  - Recovery intentionally skips to `annot_pragma_openacc_end`; if token balancing assumptions change, a broken clause can poison the rest of the pragma.
  - Several helpers accept keywords as identifier-like tokens to improve diagnostics; this is useful but can blur normal lexer/parser expectations.
  - `routine` is context-sensitive and split across decl/stmt follow-up parsers, so regressions there can affect attachment semantics.
- Study notes:
  - Start with directive decoding helpers, then `ParseOpenACCDirective`, then clause parsing.
  - Clause parsing is table-driven by enum switches rather than grammar objects; understanding `ClauseHasRequiredParens`/`OptionalParens` makes the rest easier.
  - Variable-list and integer-expression parsing deliberately defer most semantic meaning to `SemaOpenACC`; parser code is mainly about syntax shape and recovery.
