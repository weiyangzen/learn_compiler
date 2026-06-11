# Research: sources/llvm-project/clang/test/Modules/global-init.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/global-init.cpp`
Purpose: checks a module-imported global object with constructor (`const a`) is initialized and usable in another global initializer (`x = a.f()`). Role: global initialization/codegen regression across module imports. Risk: relies on internal linkage and constructor calls showing in IR.
