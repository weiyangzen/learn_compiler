# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NonNullParamChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NonNullParamChecker.cpp`
- Purpose: checks null passed to parameters that are explicitly `nonnull` or are references, and adds non-null assumptions for annotated parameters at function entry.
- Important symbols: `getNonNullAttrs()` synthesizes per-parameter bitvectors from function-level and parameter-level `NonNullAttr`; `checkPreCall()` reports direct violations and dispatches `ImplicitNullDerefEvent` for possible null-reference formation; `checkBeginFunction()` constrains top-frame annotated pointer parameters to non-null.
- Dependencies/integration: uses `AnyCall`, `CallEvent`, constraint manager dual assumptions, and event dispatch consumed by other checkers such as the NSError/CFError null-out-param logic.
- Risks/study notes: the checker only acts on defined symbolic values, has limited transparent-union support, and intentionally assumes developer annotations are trustworthy to reduce duplicate later diagnostics.
