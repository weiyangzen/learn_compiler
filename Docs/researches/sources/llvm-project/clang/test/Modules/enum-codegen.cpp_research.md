# Research: sources/llvm-project/clang/test/Modules/enum-codegen.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/enum-codegen.cpp`
Purpose: codegen regression for a variable template `var<T>` instantiated in a module importing another module that defines the same `union_type`. Role: ensures merged union type identity survives to constant initialization in IR. Risk: emitted global initializer shape is checked.
