# Research: sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Parser.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Parser.h`
- Purpose: declarative-expression parser for textual matcher syntax like `matcher(arg).bind("id")`, with optional completion support.
- Important symbols:
  - `Parser::Sema`: abstraction layer for matcher lookup/build semantics.
  - `RegistrySema`: default implementation backed by the dynamic registry.
  - Entry points: `parseMatcherExpression`, `parseExpression`, `completeExpression`.
  - Internal parser flow methods: `parseBindID`, `parseExpressionImpl`, `parseMatcherBuilder`, `parseMatcherExpressionImpl`, `parseIdentifierPrefixImpl`.
- Dependencies: `ASTMatchersInternal.h`, dynamic `Registry`, `VariantValue`, `Diagnostics`, `StringMap`.
- Integration role: converts source text into `VariantValue` / `DynTypedMatcher`, deferring semantic construction to `Sema`. This decouples syntax from matcher registry policy and also supports editor completion.
- Risks / subtle points:
  - Public API mutates `StringRef &Code` / `MatcherCode`, so callers must expect consumption/advancement semantics.
  - Completion depends on context stack entries of `(MatcherCtor, arg index)`; incorrect maintenance would degrade completion quality rather than hard-fail.
  - `isBuilderMatcher` and `buildMatcherCtor` indicate a two-phase path for builder matchers, which is easy to overlook when tracing parse behavior.
- Study notes: the class is mostly interface in this header; the key architectural fact is that parsing does not directly know matcher semantics beyond what `Sema` exposes.
