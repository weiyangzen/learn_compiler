# Research: sources/llvm-project/clang/test/Layout/ms-no-unique-address.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-no-unique-address.cpp`
Purpose: broad C++20/MSVC-specific coverage for `[[msvc::no_unique_address]]` under `-fms-compatibility`, including empty types, aligned empties, destructors, virtual bases, unions, and nonzero `dsize`/`nvsize` cases. The file is organized by namespaces (`Empty`, `POD`, `NonPOD`, `VBases`, `ZeroSize`) and uses many `static_assert`s plus detailed `CHECK` layouts to pin down offset reuse rules, when distinct empty subobjects must get unique addresses, and where Clang intentionally diverges from MSVC. Integration role: this is a high-value ABI regression suite for MS empty-subobject placement; risks are subtle behavior changes around destructor/non-POD status, virtual inheritance, and zero-sized union/struct handling.
