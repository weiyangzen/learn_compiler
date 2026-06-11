# Research: sources/llvm-project/clang/test/Modules/glob-delete-with-virtual-dtor.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/glob-delete-with-virtual-dtor.cpp`
Purpose: codegen regression for deleting destructors selecting between global and class-specific `operator delete` when imported from modules, especially on MSVC ABIs. Role: verifies emitted deleting destructor branches on the correct flags and calls the correct delete. Risk: target/ABI-specific IR pattern test.
