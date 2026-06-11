# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TrustReturnsNonnullChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TrustReturnsNonnullChecker.cpp`
- Purpose: constrains pointer returns from declarations annotated `returns_nonnull`.
- Important symbols/configuration: `TrustReturnsNonnullChecker::checkPostCall`, `isNonNullPtr`, `ReturnsNonNullAttr`.
- Dependencies: declaration attributes, `CallEvent`, analyzer `assume`.
- Integration role: lightweight post-call refinement; if a call returns a pointer and the declaration has `ReturnsNonNullAttr`, the return location is assumed non-null.
- Risks: trusts the declaration blindly; no system-header or receiver-null caveats like `TrustNonnullChecker`.
- Study notes: this checker is intentionally minimal and attribute-driven.
