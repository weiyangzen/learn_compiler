# Research: sources/llvm-project/clang/test/CodeCompletion/constexpr.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/constexpr.cpp`
Regression ensuring constexpr function bodies are instantiated/evaluated enough for completion in dependent contexts. `S<f()>` should complete `type`, so the key dependency is compile-time evaluation of `f()` before code completion on the specialized template.
