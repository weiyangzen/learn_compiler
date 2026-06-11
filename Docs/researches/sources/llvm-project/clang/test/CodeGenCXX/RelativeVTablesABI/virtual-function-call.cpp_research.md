# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/virtual-function-call.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/virtual-function-call.cpp`
Purpose: verifies the core dispatch lowering for a normal virtual call. `A_foo` must load the vtable pointer, use `llvm.load.relative.i32` at offset 0 to recover the target, and then call it. This is the minimal consumer-side test for relative tables; any regression here breaks all virtual dispatch.
