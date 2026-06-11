# Research: sources/llvm-project/clang/test/Modules/Reachability-func-ret.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Reachability-func-ret.cpp`
Purpose: analogous test for a hidden return type `t` in exported `foo()`. Role: ensures callers can use the function even when the concrete return type is not named explicitly. Risk: depends on “reachable through interface” rules, not name visibility.
