# Research: sources/llvm-project/clang/test/SemaCXX/ms_struct.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms_struct.cpp`
- `Purpose / integration`: Tests `#pragma ms_struct` / `-fms-layout-compatibility=microsoft` layout behavior and warnings/errors for unsupported cases with bases or virtual functions.
- `Key points`: `B` and `C` are intentionally problematic under ms-struct; `offsetof` assertions verify resulting field placement/alignment. Study note: this is about layout-compatibility warnings, not exact Windows ABI emulation for all class forms.
