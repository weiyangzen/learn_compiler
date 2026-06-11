# Research: sources/llvm-project/clang/unittests/Format/FormatTestMacroExpansion.cpp

Source group: `group-006120-8904c27df671`
Grouped report: `Docs/researches/groups/group-006120-8904c27df671_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestMacroExpansion.cpp`
- Purpose: regression tests for formatter support of user-configured macro expansions, especially cases where macros should behave like declarations, statements, signatures, or control-flow fragments during formatting.
- Important symbols/configuration: `FormatTestMacroExpansion` inherits `FormatTestBase`. Tests populate `Style.Macros` with rewrite specs such as `CLASS=class C {`, `ID(x)=x`, `CALL(x)=f([] { x })`, `ASSIGN_OR_RETURN(...)`, and `MOCK_METHOD(...)`, then validate `verifyFormat` / `verifyIncompleteFormat` behavior under different `ColumnLimit`s.
- Dependencies: `FormatTestBase.h` and `FormatStyle::Macros`. The tests exercise the formatter’s macro-expansion-aware token annotation and incomplete-format handling rather than compile-time preprocessing.
- Integration role: this suite is the behavioral contract for configurable macro semantics, showing that clang-format can reinterpret macro invocations as if they expand to structured code while still formatting the original source spelling. It also checks recovery after malformed or unbalanced expansions.
- Risks: comments explicitly document current limitations. `FIXME`s note arbitrary formatting failures when logical lines end mid-macro and difficulty propagating parse errors for unbalanced braces/parens from macro expansions. This is a fragile area because fake syntax trees are reconstructed from user strings.
- Study notes: focus on `Style.Macros` examples and the contrast between `verifyFormat` and `verifyIncompleteFormat`. The `ASSIGN_OR_RETURN` and `MOCK_METHOD` cases show realistic production macros the feature is meant to support.
