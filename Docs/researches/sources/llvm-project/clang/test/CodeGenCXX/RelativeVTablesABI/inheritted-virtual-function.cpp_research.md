# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inheritted-virtual-function.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inheritted-virtual-function.cpp`
Purpose: checks vtable layout when a derived class inherits a virtual without overriding it and adds a new one. `B`’s relative vtable must reference `A::foo` for the inherited slot and `B::bar` for the new slot, proving slot ownership is structural, not tied to the defining class. Integration-wise this exercises vtable emission plus dispatch through both `A*` and `B*`; the main risk is incorrect slot population when inheritance and addition coexist.
