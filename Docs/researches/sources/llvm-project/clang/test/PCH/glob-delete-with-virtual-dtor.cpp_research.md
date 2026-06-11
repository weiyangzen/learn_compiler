# Research: sources/llvm-project/clang/test/PCH/glob-delete-with-virtual-dtor.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/glob-delete-with-virtual-dtor.cpp`
Purpose: consumer/codegen check for the global-delete-vs-class-delete fixture under Win32/Win64 MS ABI. Important symbols are `call_in_pch_function()`, `out_of_pch_tests()` deleting `S*` with `::delete`, and IR checks on deleting destructor branches. Dependencies/integration: MS ABI deleting destructor codegen imported from PCH. Risk/study note: very ABI-sensitive; the checked mangled names and delete-selection logic are the point.
