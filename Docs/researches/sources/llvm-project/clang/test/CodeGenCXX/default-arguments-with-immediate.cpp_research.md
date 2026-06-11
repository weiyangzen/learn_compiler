# Research: sources/llvm-project/clang/test/CodeGenCXX/default-arguments-with-immediate.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default-arguments-with-immediate.cpp`
Purpose: verifies default arguments and default member initializers that include consteval pieces still emit only the non-immediate runtime parts. Important symbols are `immediate`, `ext`, `not_immediate`, `A::a`, `f`, and `never_referenced`; checks confirm `ext()`/`not_immediate()` are emitted when used, while unused non-immediate helpers stay un-emitted. Integration role: combines default-argument instantiation with immediate evaluation pruning.
