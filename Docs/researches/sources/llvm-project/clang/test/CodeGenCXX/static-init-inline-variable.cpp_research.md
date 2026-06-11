# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-inline-variable.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-inline-variable.cpp`
C++17 inline-variable sequencing test across three patterns: deferred scalar chain, mixed object/scalar chain, and non-deferred object chain. The entire point is the order of `llvm.global_ctors` entries keyed to the inline variable symbols. Risk is wrong dependency ordering among inline variables with dynamic initialization, especially when object constructors and scalar expressions interleave.
