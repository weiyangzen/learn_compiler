# Research: sources/llvm-project/clang/test/CodeGenCXX/no-unique-address-3.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-unique-address-3.cpp`
Purpose: fdump-record-layouts and LLVM type test for many `[[no_unique_address]]` layout corner cases involving empties, bitfields, unions, enums, final classes, padding, and nested anonymous unions. Important symbols are `Second`, `Foo`, `Bar`, `IntFieldClass`, `UnionClass`, `NoBaseField`, `Union2Class`, and `Q`. Dependencies/integration: C++20 layout engine and LLVM record type lowering on AArch64. Risks/study notes: best treated as a layout reference suite; offsets and “dsize/nvsize” details are intentionally pinned.
