# Research: sources/llvm-project/clang/test/Modules/Reachability-func-default-arg.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Reachability-func-default-arg.cpp`
Purpose: tests that a non-exported type `t` used only in an exported function’s default argument remains sufficiently reachable for `foo()`. Role: reachability regression for default-argument materialization. Risk: subtle because `t` itself is not exported.
