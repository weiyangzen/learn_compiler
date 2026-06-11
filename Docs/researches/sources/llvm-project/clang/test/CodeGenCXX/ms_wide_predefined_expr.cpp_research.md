# Research: sources/llvm-project/clang/test/CodeGenCXX/ms_wide_predefined_expr.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms_wide_predefined_expr.cpp`
Purpose: verifies `__FUNCTION__` can be widened through macro concatenation into a UTF-16 string literal under MS extensions. Key symbols are macros `STR2WSTR` and function `func()`. Dependencies/integration: MS predefined expr spelling plus wide literal constant emission. Risks/study notes: check is mostly on the generated wide string global’s contents.
