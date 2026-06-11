# Research: sources/llvm-project/clang/test/ExtractAPI/global_var_template_partial_spec.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_var_template_partial_spec.cpp`
Regression for variable template partial specialization. It expects a primary template `Foo<X, Y>` plus partial specialization `Foo<int, Z>` with precise ID `c:@VP>1#T@Foo>#I#t0.0` and specialization-specific `swiftGenerics` containing only `Z`. Risk: this area is easy to break because dependent/non-dependent template arguments mix in both declaration text and USR formation.
