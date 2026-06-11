# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/parent-vtable-in-comdat.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/parent-vtable-in-comdat.cpp`
Purpose: validates a mixed case where only the parent vtable must be emitted in this TU and placed in COMDAT because `A` has no out-of-line key function. The file also checks RTTI/type-name emission and that inline `A::foo` is `linkonce_odr` COMDAT. Risk centers on ownership of base-class metadata when only parent instances are materialized.
