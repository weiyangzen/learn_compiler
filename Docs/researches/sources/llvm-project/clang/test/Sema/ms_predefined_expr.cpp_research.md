# Research: sources/llvm-project/clang/test/Sema/ms_predefined_expr.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms_predefined_expr.cpp`
- Purpose: validates Microsoft predefined identifiers like `__FUNCTION__`, `__FUNCSIG__`, `__FUNCDNAME__`, and wide variants in constexpr, concatenation, array init, and encoding contexts.
- Key symbols: `ASSERT_EQ`, `ASSERT_EQ_TY`, tests `test_value`, `test_concat`, `test_wide_concat`, `test_encoding`, `test_udliteral`, and global-scope misuse cases.
- Integration/risk/study: mixes warning behavior, constant evaluation, literal concatenation typing, Unicode spelling, and new constant interpreter parity; diagnostics are intentionally exhaustive.
