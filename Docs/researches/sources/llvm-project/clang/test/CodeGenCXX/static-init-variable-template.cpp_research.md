# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-variable-template.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-variable-template.cpp`
Same sequencing idea as the previous file, but for C++14 variable templates computing Fibonacci values. The recursive dependencies in `Fib` and `Fib2` are encoded as ordered `llvm.global_ctors` entries. This is a good reference when studying how Clang schedules dynamic initialization for variable template specializations.
