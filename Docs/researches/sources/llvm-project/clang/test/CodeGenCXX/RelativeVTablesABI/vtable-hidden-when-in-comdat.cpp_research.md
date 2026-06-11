# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/vtable-hidden-when-in-comdat.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/vtable-hidden-when-in-comdat.cpp`
Purpose: ensures COMDAT-emitted relative vtables are `hidden`, not `private`, so the symbol can still serve as a COMDAT key. The public-facing `_ZTV1B` remains an alias to `_ZTV1B.local`. This is a subtle linkage rule test; risk is choosing overly-restrictive visibility and making the COMDAT unusable to the linker.
