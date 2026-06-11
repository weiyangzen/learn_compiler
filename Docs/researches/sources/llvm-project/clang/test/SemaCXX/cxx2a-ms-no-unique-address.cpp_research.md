# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-ms-no-unique-address.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-ms-no-unique-address.cpp`
Purpose: tests MSVC-specific `[[msvc::no_unique_address]]` acceptance/rejection and cross-target behavior. Important symbols are invalid applications to globals/functions/types/bit-fields, duplicated attributes, `__has_cpp_attribute(no_unique_address)`, and layout-compatibility assertions. Integration role is target-conditional attribute handling; risk is inconsistent Windows-vs-non-Windows parsing and ABI/layout modeling.
