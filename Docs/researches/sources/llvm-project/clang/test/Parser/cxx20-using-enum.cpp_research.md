# Research: sources/llvm-project/clang/test/Parser/cxx20-using-enum.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx20-using-enum.cpp`
- Purpose: negative tests for malformed `using enum`.
- Key items: `using enum A::+;`, bare `using enum;`, `using enum class;`, `using enum enum q;`.
- Role / risks / notes: narrow grammar check for the new using-enum form.
