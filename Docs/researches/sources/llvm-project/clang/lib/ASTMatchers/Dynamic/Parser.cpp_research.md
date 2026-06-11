# Research: sources/llvm-project/clang/lib/ASTMatchers/Dynamic/Parser.cpp

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/Dynamic/Parser.cpp`
- Purpose: recursive-descent parser and tokenizer for dynamic matcher expressions, including code completion support.
- Important symbols:
  - `Parser::TokenInfo`: token model, including `TK_CodeCompletion` and chained-call identifiers `bind` / `with`.
  - `Parser::CodeTokenizer`: tokenizes identifiers, numbers, strings, punctuation, comments, and completion offsets while tracking line/column.
  - `parseExpressionImpl`, `parseIdentifierPrefixImpl`, `parseMatcherExpressionImpl`, `parseMatcherBuilder`, `parseBindID`: main parsing routines.
  - `Parser::Sema` and `RegistrySema`: semantic interface and default registry-backed implementation.
- Dependencies:
  - Uses `Registry` for matcher lookup/building, `Diagnostics` for errors, `VariantValue` for literal/matcher results, and Clang char-info helpers.
- Integration role:
  - Front end for runtime matcher strings. It resolves named values, matcher calls, `.bind("id")`, builder matchers with `.with(...)`, and completion candidates based on current argument context.
  - `parseMatcherExpression()` ensures the final expression is a single typed matcher, not just any variant value.
- Risks:
  - Number tokenization is permissive and tries to infer float vs integer from syntax; malformed literals become tokenizer errors before parse stage.
  - Newlines are significant enough to produce explicit parser diagnostics but are also skipped in many contexts; this can make edge cases subtle.
  - `.with(...)` is only valid for builder matchers; elsewhere it yields a registry diagnostic.
- Study notes:
  - `ContextStack` drives completion typing: each nested matcher call records current constructor plus argument index.
  - The parser intentionally continues after some lookup failures to keep completion suggestions available.
