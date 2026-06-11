# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inline-virtual-function.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inline-virtual-function.cpp`
Purpose: tests interaction between relative vtables and inline virtual members when the class still has a non-inline key function. `A::foo` is the key function, so the vtable must not be in a COMDAT, while inline `A::bar` being COMDAT should not perturb vtable/stub shape. This is a codegen ownership test: risk is coupling COMDAT decisions for methods to vtable linkage incorrectly.
