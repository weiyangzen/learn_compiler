# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-test-unreachable.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-test-unreachable.cpp`
Minimal regression proving `__builtin_bzero` still produces an unsafe-call warning even when wrapped through a `bzero` macro and helper function. It protects a previously unreachable/suppressed path in builtin handling.
