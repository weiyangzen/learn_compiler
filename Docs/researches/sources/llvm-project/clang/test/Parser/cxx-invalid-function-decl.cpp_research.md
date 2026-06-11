# Research: sources/llvm-project/clang/test/Parser/cxx-invalid-function-decl.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-invalid-function-decl.cpp`
- Purpose: regression suite for malformed member-initializer syntax in non-constructors and constructor base/member initializer lists.
- Key items: `f1/f2/f3`, templates `Base1/Base2`, `struct S` constructors, `GH113722`.
- Role / risks / notes: protects against infinite loops / bad skipping when `::new`, `::delete`, stray `::`, or broken default args appear in function-declarator contexts.
