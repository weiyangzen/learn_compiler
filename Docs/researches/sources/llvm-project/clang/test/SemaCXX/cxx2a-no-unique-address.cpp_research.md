# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-no-unique-address.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-no-unique-address.cpp`
Purpose: same shape as the MSVC test but for standard `[[no_unique_address]]`, accepted on GNU targets and warned unknown on Windows in this test setup. Important coverage is valid member usage versus invalid globals/functions/bit-fields/type positions. Integration role is attribute appertainment diagnostics and target gating.
