# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-dealloc.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-dealloc.cpp`
Purpose: regression coverage for multiple `operator delete` overloads in a promise type. `task::promise_type` and `generator::promise_type` ensure coroutine lowering accepts ordinary and sized delete sets without ambiguity or crashes. Integration role is deallocation-path robustness rather than detailed diagnostics.
