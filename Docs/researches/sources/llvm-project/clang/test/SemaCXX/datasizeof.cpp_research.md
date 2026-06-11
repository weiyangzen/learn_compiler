# Research: sources/llvm-project/clang/test/SemaCXX/datasizeof.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/datasizeof.cpp`
- Purpose: tests Clang’s `__datasizeof` extension, which measures data size excluding reusable tail padding.
- Important symbols: `HasPadding`, `HasUsablePadding`, incomplete-type rejection, expression form `__datasizeof(*p)`, templated `data_size_of`, and self-reference in `struct S { int i = __datasizeof(S); ... }`.
- Dependencies/configuration: Linux triple, with and without the experimental constant interpreter.
- Integration role: extension semantics and constexpr usability coverage for layout-sensitive tooling/codegen consumers.
- Risks/study notes: key distinction is ordinary padding vs “usable” padding in non-trivial types; incomplete-type rejection is explicit.
