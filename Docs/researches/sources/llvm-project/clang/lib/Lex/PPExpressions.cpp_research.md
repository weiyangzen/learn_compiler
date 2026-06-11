# Research: sources/llvm-project/clang/lib/Lex/PPExpressions.cpp

Source group: `group-004948-33764864a640`
Grouped report: `Docs/researches/groups/group-004948-33764864a640_research.md`

## `sources/llvm-project/clang/lib/Lex/PPExpressions.cpp`

Purpose: parses and evaluates integer constant expressions used in preprocessing conditions, primarily `#if` / `#elif`, with preprocessor-specific semantics for macro expansion, `defined`, diagnostics, and short-circuiting.

Important symbols/configuration:
- `PPValue`: local carrier for `APSInt` value plus source range and optional identifier provenance.
- `DefinedTracker`: tracks whether a parsed subtree is `defined(X)`, `!defined(X)`, or unknown; used to recover `#ifndef`-equivalent forms.
- Core parsing/evaluation functions: `EvaluateValue`, `EvaluateDefined`, `EvaluateDirectiveSubExpr`, `getPrecedence`, `diagnoseUnexpectedOperator`.
- Public entrypoints: `Preprocessor::EvaluateDirectiveExpression(...)`.
- Standard library helper path: `getCXXStandardLibraryVersion`, `getStdLibCxxVersion`, `NeedsStdLibCxxWorkaroundBefore`.

Dependencies and integration:
- Uses `Preprocessor` lexing APIs (`LexNonComment`, `LexUnexpandedNonComment`, `DiscardUntilEndOfDirective`) and macro state (`getMacroDefinition`, `markMacroAsUsed`, warnings/callbacks).
- Numeric and character parsing depend on `NumericLiteralParser`, `CharLiteralParser`, target widths/sign rules from `TargetInfo`, and diagnostics from `LexDiagnostic`.
- Results are consumed by directive handlers in `PPDirectives.cpp` for actual conditional inclusion behavior.

Semantics and behavior:
- Evaluates in `intmax_t`/`uintmax_t` width from `TargetInfo`.
- Handles identifiers not expanded to macros as `0`, with `-Wundef`-style diagnostics and optional prefix-based warnings.
- Implements unary operators, binary precedence, ternary `?:`, comma operator rules, overflow/division-by-zero diagnostics, and short-circuit liveness so dead branches suppress evaluation diagnostics.
- `defined` is parsed specially and warns when produced via macro expansion because standard behavior is undefined there.
- In single-file/single-module parse modes, once undefined identifiers are seen, expression parsing can intentionally abort early to avoid evaluating the rest.

Risks / subtle behavior:
- Evaluation intentionally mixes language rules with preprocessor deviations; signedness promotion and overflow warnings are easy regression points.
- `IncludedUndefinedIds` is overloaded as both a semantic result and a mode-control flag for single-file/module parse behavior.
- Ternary / comma precedence and dead-branch liveness are hand-rolled recursive-descent logic; changes need careful precedence validation.
- `EvaluateDirectiveExpression` temporarily forces `DisableMacroExpansion = false`, which is deliberate for GCC-like behavior in directive expressions inside otherwise odd contexts.

Study notes:
- `EvaluateValue` handles all primaries and unary operators; `EvaluateDirectiveSubExpr` handles precedence climbing and binary semantics.
- The best conceptual split is “token-to-value” versus “value-to-expression tree without building an AST”.
- The stdlib-version helpers are a separate utility path: they inspect predefined macro bodies directly rather than participating in `#if` parsing.
