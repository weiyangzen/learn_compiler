# Research: sources/llvm-project/clang/test/SemaTemplate/default-arguments-ast-print.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/default-arguments-ast-print.cpp`
Purpose: AST-printing regression for preserving default template arguments and typedef spelling in printed explicit specializations and typedefs.

- Configuration: `%clang_cc1 -ast-print | FileCheck`.
- Important symbols: `Foo<T, U = double>`, explicit specialization `Foo<int, double>`, alias `int_type`.
- Dependencies: AST printer, specialization spelling preservation.
- Integration role: checks that printed output uses the instantiated/sugared forms users expect (`Foo<int_type, double>::method1`, `typedef Foo<int>`).
- Risks: presentation-only but easy to regress when printer canonicalizes too aggressively.
- Study notes: this is not a semantic test; it is about emitted source-like text.
