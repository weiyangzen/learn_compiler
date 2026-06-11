# Research: sources/llvm-project/clang/test/AST/ast-print-packindexingexpr.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-packindexingexpr.cpp`
Tiny C++2c printer test for pack indexing syntax `params...[N]`. The only important symbol is template `foo`; role is to preserve new syntax in `-ast-print`, with the obvious risk that parser/printer support for fresh standard features changes shape.
