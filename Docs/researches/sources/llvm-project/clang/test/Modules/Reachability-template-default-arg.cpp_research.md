# Research: sources/llvm-project/clang/test/Modules/Reachability-template-default-arg.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Reachability-template-default-arg.cpp`
Purpose: tests reachability through template default arguments: `A<>` should work, explicit `A<t>` should fail because `t` is not visible. Role: distinguishes reachability from ordinary lookup. Risk: good study case for exported template interfaces.
