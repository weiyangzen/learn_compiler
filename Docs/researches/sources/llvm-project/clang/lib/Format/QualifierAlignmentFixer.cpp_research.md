# Research: sources/llvm-project/clang/lib/Format/QualifierAlignmentFixer.cpp

Source group: `group-004911-3b0fdb65c178`
Grouped report: `Docs/researches/groups/group-004911-3b0fdb65c178_research.md`

## `sources/llvm-project/clang/lib/Format/QualifierAlignmentFixer.cpp`
- Purpose: implements a `TokenAnalyzer` pass that rewrites qualifier placement and ordering according to `FormatStyle::QualifierOrder`, covering both “left” (`const int`) and “right/east” (`int const`) styles.
- Important symbols:
  - `addQualifierAlignmentFixerPasses`: expands one style setting into multiple analyzer passes, one per qualifier token, split around `"type"`.
  - `replaceToken`, `removeToken`, `insertQualifierAfter`, `insertQualifierBefore`, `rotateTokens`: low-level text rewrite helpers built on `tooling::Replacement`.
  - `isQualifier`, `isConfiguredQualifier`, `isQualifierOrType`, `isConfiguredQualifierOrType`: token classification gates that decide how far a move/sort may extend.
  - `LeftRightQualifierAlignmentFixer::analyzeRight` and `analyzeLeft`: main rewrite logic; both walk token streams and either rotate qualifier runs or move a qualifier across type syntax.
  - `prepareLeftRightOrderingForQualifierAlignmentFixer`: splits the configured order into left-side reversed passes and right-side forward passes; asserts `"type"` exists.
- Dependencies and assumptions:
  - Heavily depends on `FormatToken` links (`Next`, `Previous`, `MatchingParen`), token kinds, `AnnotatedLine`, and keyword metadata from `FormatTokenLexer`.
  - Uses semantic-ish helpers like `isTypeName(LangOpts)`, `ClosesTemplateDeclaration`, `ClosesRequiresClause`, `isPossibleMacro()`, so correctness depends on prior annotation and lexing.
  - Replacements operate on raw source ranges, not AST nodes.
- Integration role: one formatter sub-pass inside clang-format’s token-analysis pipeline. It is applied per affected annotated line and skips preprocessor directives and finalized lines.
- Risks:
  - Logic is token-pattern driven and intentionally conservative, but still fragile around edge syntax, macros, and unusual declarators.
  - `analyzeRight`/`analyzeLeft` encode many special cases inline; extending qualifier support or C++ syntax support risks regressions.
  - Error handling for replacement conflicts is only stderr logging.
  - Header member `QualifierTokens` is not used here, suggesting stale state or unfinished refactor surface.
- Study notes:
  - Read `prepareLeftRightOrderingForQualifierAlignmentFixer` first: it explains why multiple ordered passes are needed.
  - Then trace `fixQualifierAlignment` -> `analyzeLeft`/`analyzeRight`.
  - `rotateTokens` is the core “reorder without reparse” primitive; many behaviors reduce to choosing the correct range endpoints.
