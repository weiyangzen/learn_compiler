# Research: sources/llvm-project/clang/test/Index/Core/index-source.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Core/index-source.cpp`
Purpose: exhaustive `c-index-test core -print-source-symbols` regression for C++ source indexing, using `FileCheck` plus `-include-locals` to verify symbol kinds, USRs, mangled names, relations, and containment. Important coverage includes constructors/destructors, inheritance, typedef/using aliases, primary/partial/full template specializations, pseudo-override matching in specializations, default arguments/template defaults, namespace aliases, structured bindings, deduction guides, `static_assert`, `__builtin_offsetof`, and C++17 syntax; risk is very high line/column sensitivity and broad coupling to Clang indexer behavior, so even small syntax/comment edits can invalidate many checks.
