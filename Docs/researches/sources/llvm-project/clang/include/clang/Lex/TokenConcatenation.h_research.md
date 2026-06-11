# Research: sources/llvm-project/clang/include/clang/Lex/TokenConcatenation.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/TokenConcatenation.h`

- **Purpose:** Encapsulates the “do these adjacent tokens require whitespace?” decision used when re-emitting tokens without changing meaning.
- **Important symbols / deps:** `TokenConcatenation` stores a reference to `Preprocessor` and a per-token-kind `TokenInfo` table with `AvoidConcatInfo` classification (`aci_never_avoid_concat`, `aci_custom_firstchar`, `aci_custom`, `aci_avoid_equal`). Public API is `AvoidConcat(const Token &PrevPrevTok, const Token &PrevTok, const Token &Tok)`.
- **Integration / risks / study notes:** This is a small interface over logic that is usually performance-sensitive in pretty-printing / preprocessed output generation. The presence of `PrevPrevTok` suggests context-sensitive cases beyond simple pairwise concatenation. Real behavior lives in the implementation file; this header mainly exposes the policy shape.
