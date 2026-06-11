# Research: sources/llvm-project/clang/test/Sema/hlsl_matrix_layout_non_hlsl.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/hlsl_matrix_layout_non_hlsl.cpp`
Purpose: confirms HLSL keywords `row_major` and `column_major` remain ordinary identifiers in non-HLSL C++ mode. Important symbols/config: Linux triple, C++17, globals and locals using those names, and `expected-no-diagnostics`; integration role is lexer/parser mode isolation; risk/study note: guards against accidental keyword leakage from HLSL support.
