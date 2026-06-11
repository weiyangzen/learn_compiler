# Research: sources/llvm-project/clang/test/ExtractAPI/non_type_template.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/non_type_template.cpp`
Stress test for C++ template parameter rendering in SGF. It covers non-type template parameters with defaults, partial specialization on a non-type value, deeply nested template-template parameter packs, defaulted template-template parameters referencing `Foo`, instantiated global variable `var`, and an in-template typedef using `Foo<T>`; all checks are via `FileCheck` on `declarationFragments` and precise IDs. Risk: very high brittleness, but it is a strong reference for Clang’s template USR/declaration fragment encoding.
