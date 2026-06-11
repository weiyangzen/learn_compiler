# Research: sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation.cpp`
Purpose: large coverage file for explicit instantiation syntax, matching, exception-spec matching, undefined static data members, ambiguous references, invalid definitions, and nested-member cases. Key symbols include `X0`, `X2`, `Foo`, `undefined_static_data_member::*`, `PR21942`, and `Qualified::C<int>::D::f`; integration spans parser, overload matching, variable-template handling, and exception-spec comparison, with high risk in edge-case diagnostics and “does not refer” resolution.
