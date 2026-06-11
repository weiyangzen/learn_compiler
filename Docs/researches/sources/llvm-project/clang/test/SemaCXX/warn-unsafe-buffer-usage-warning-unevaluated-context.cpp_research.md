# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-warning-unevaluated-context.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-warning-unevaluated-context.cpp`
Verifies unsafe-buffer notes are suppressed in unevaluated contexts such as `sizeof`, `decltype`, `__typeof`, `noexcept`, and `typeid`, but can still appear in selected `_Generic` branches that are evaluated semantically. Integration role is expression-context filtering in the unsafe-buffer visitor.
