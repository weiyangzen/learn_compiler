# Research: sources/llvm-project/clang/test/AST/ast-print-out-of-line-func.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-out-of-line-func.cpp`
C++ AST-printer test for out-of-line definitions of nested classes, operators, conversions, templates, explicit specializations, and nested template members. Symbols like `ns::Wrapper::Inner`, `TemplateRecord`, and `OuterTemplateRecord<T>::Inner<U>` are used to lock qualification syntax in printed declarations; risk centers on pretty-printer regressions for scopes, operators, and template prefix stacking.
