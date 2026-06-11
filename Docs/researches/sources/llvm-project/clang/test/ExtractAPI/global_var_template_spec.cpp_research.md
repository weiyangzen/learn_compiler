# Research: sources/llvm-project/clang/test/ExtractAPI/global_var_template_spec.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_var_template_spec.cpp`
Covers full specialization of a global variable template. It verifies the primary symbol and a second symbol of kind `Global Variable Template Specialization` for `Foo<int>` with precise ID `c:@Foo>#I`, again omitting initializer text from the rendered declaration. Study note: compare this with the partial-specialization test to see how Clang differentiates `c:@Foo>#I` vs `c:@VP...`.
