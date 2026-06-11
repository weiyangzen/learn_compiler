# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/overriden-virtual-function.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/overriden-virtual-function.cpp`
Purpose: covers the standard derived-override case. `B`’s vtable must contain relative references to `B::foo` and `B::bar`, replacing the inherited `A::foo` slot. This is a baseline override-layout test; the main risk is stale base-method references surviving in derived tables.
