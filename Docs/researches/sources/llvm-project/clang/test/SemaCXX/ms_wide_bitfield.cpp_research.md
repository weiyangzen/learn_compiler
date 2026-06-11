# Research: sources/llvm-project/clang/test/SemaCXX/ms_wide_bitfield.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms_wide_bitfield.cpp`
- `Purpose / integration`: Checks MS-layout-compatible diagnostics for bit-field widths wider than their declared types.
- `Key points`: `char a:9`, `int b:33`, and `bool c:9` all error; `sizeof(A)` is asserted as 1. Small but ABI-sensitive negative test.
