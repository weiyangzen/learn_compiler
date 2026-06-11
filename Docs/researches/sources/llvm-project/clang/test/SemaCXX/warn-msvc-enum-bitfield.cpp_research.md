# Research: sources/llvm-project/clang/test/SemaCXX/warn-msvc-enum-bitfield.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-msvc-enum-bitfield.cpp`
Purpose: tests `-Wsigned-enum-bitfield` portability warnings for enums used as bitfields when Microsoft ABI defaults to signed underlying enums. It distinguishes implicit underlying types from explicit signed/unsigned ones; integration is ABI portability diagnostics, not core type correctness.
