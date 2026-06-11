# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/simple-vtable-definition.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/simple-vtable-definition.cpp`
Purpose: baseline definition test for a simple single-virtual class under the relative ABI. It checks `.local` hidden storage, public aliasing, RTTI/type-name emission, and a COMDAT RTTI proxy used for relative reference materialization. Study note: this is the simplest reference file for understanding the “hidden local + public alias + relative i32 entries” pattern.
