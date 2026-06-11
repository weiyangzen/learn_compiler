# Research: sources/llvm-project/clang/test/Modules/explicit-build-extra-files.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build-extra-files.cpp`
Purpose: verifies explicitly loading module files does not create implicit-cache side files like `modules.timestamp` or `modules.idx`. Role: explicit-build isolation regression. Risk: filesystem-side effects only.
