# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/parent-and-child-in-comdats.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/parent-and-child-in-comdats.cpp`
Purpose: tests cross-COMDAT emission when both base and derived classes only have inline virtual definitions. Both `A` and `B` get COMDAT-scoped functions, RTTI, proxies, and relative vtables, and `func()` forces both tables to be referenced. Integration role is ODR-safe multi-class emission under the relative ABI; risk is mismatched COMDAT grouping between methods, RTTI, and vtables.
