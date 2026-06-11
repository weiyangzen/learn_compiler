# Research: sources/llvm-project/clang/lib/Format/QualifierAlignmentFixer.h

Source group: `group-004911-3b0fdb65c178`
Grouped report: `Docs/researches/groups/group-004911-3b0fdb65c178_research.md`

## `sources/llvm-project/clang/lib/Format/QualifierAlignmentFixer.h`
- Purpose: declares the qualifier-alignment formatter API and the `LeftRightQualifierAlignmentFixer` analyzer class.
- Important symbols:
  - `AnalyzerPass`: function type returning `(Replacements, penalty)` from an `Environment`.
  - `addQualifierAlignmentFixerPasses`: public entry point for building the pass list from style.
  - `prepareLeftRightOrderingForQualifierAlignmentFixer`: shared ordering helper.
  - `LeftRightQualifierAlignmentFixer`: concrete `TokenAnalyzer` with `analyze`, `fixQualifierAlignment`, `analyzeRight`, `analyzeLeft`, and `getTokenFromQualifier`.
- Dependencies:
  - Inherits from `TokenAnalyzer`, so it plugs into the generic lex/parse/annotate/analyze pipeline.
  - Exposes `FormatToken`, `LangOptions`, `AdditionalKeywords`, `tooling::Replacements`, and `SourceManager` types through method signatures.
- Integration role: defines the contract used by the formatter to schedule qualifier-rewrite passes after token annotation.
- Risks:
  - The public surface is fairly low-level; callers must provide already-annotated token streams through the standard analyzer lifecycle.
  - `QualifierTokens` member exists but is not wired by the constructor or used by visible methods.
- Study notes:
  - This header is mainly structural; most behavior lives in the `.cpp`.
  - The presence of both per-qualifier pass construction and per-token analysis methods indicates the design prefers repeated simple passes over one global reorder pass.
