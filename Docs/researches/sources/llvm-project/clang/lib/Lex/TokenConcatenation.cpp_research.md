# Research: sources/llvm-project/clang/lib/Lex/TokenConcatenation.cpp

Source group: `group-004950-3dd4e21ab13e`
Grouped report: `Docs/researches/groups/group-004950-3dd4e21ab13e_research.md`

## `sources/llvm-project/clang/lib/Lex/TokenConcatenation.cpp`
- Purpose: implements `TokenConcatenation`, the preprocessor-side spacing policy that decides when emitted tokens need whitespace so `-E` output re-lexes to the same token stream.
- Important symbols: `IsStringPrefix` recognizes literal prefixes (`L`, `u`, `U`, `u8`, raw forms) gated by `CPlusPlus11`; `IsIdentifierStringPrefix` checks whether an identifier token spells one of those prefixes without always materializing full spelling; `GetFirstChar` is a fast-path extractor; the constructor initializes `TokenInfo` bitflags (`aci_custom`, `aci_custom_firstchar`, `aci_avoid_equal`) by token kind and language mode.
- Core logic: `AvoidConcat` first exempts some module/header-unit annotation + `;` cases, then conservatively forces spaces for printable annotations, skips work if the original source had adjacent spellings, and otherwise dispatches by previous token kind to detect problematic merges such as identifiers + literals, number continuations, `>>`, `::`, `##`, `->*`, and C++20 `<=>`.
- Dependencies: tightly coupled to `Preprocessor`, `SourceManager`, `LangOptions`, `Token`, token kinds, and `CharInfo` helpers like `isDigit` / `isPreprocessingNumberBody`.
- Integration role: this is formatting correctness infrastructure for preprocessor output and macro-expanded text; it is not about parsing semantics directly, but preserving them after textual emission.
- Risks / study notes: behavior is intentionally conservative, so extra spaces are acceptable but missed spaces are correctness bugs; the per-token switch and constructor table must stay synchronized with evolving token kinds and new language features; C++11/17/20 branches materially change concatenation behavior.
