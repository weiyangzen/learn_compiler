# Research: sources/llvm-project/clang/test/Modules/Reachability-template-instantiation.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Reachability-template-instantiation.cpp`
Purpose: checks that module interface `Use` can mix header-defined `Wrapper<T>` with imported module-defined `Wrapper2<T>` across interface and implementation units. Role: regression for template instantiation reachability across named modules and header includes. Risk: split-file layout matters more than code complexity.
