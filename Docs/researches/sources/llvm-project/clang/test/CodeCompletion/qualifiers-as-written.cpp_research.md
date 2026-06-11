# Research: sources/llvm-project/clang/test/CodeCompletion/qualifiers-as-written.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/qualifiers-as-written.cpp`
Tests that completion preserves qualifiers exactly as written in signatures rather than canonicalizing them away. `foo::type`, `::foo::type`, `::foo::foo::type`, `bar`, `ns::bar`, and `ns::baz` are used to verify output formatting stability for member and free-function completions.
