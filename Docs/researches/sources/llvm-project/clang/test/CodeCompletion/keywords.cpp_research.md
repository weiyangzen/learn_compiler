# Research: sources/llvm-project/clang/test/CodeCompletion/keywords.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/keywords.cpp`
Large pre-C++20/C++11 keyword-completion matrix across top level, parameter lists, class qualifiers, function qualifiers, static members, and overrides. The key study value is context-sensitive filtering: e.g. `final` only in class/member-qualifier positions, `noexcept` only on functions, and top-level availability of `constexpr`, `thread_local`, and patterns.
