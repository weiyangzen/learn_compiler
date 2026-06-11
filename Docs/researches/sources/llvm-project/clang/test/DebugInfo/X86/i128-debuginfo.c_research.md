# Research: sources/llvm-project/clang/test/DebugInfo/X86/i128-debuginfo.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/X86/i128-debuginfo.c`
Purpose: regression test that optimized IR still carries a `dbg_value` for `__int128_t` arguments. Important pieces are `-O1`, limited debug info, and `CHECK-LABEL` on `add(i128 %a)`. Risk/study: narrow but useful for large-integer variable location tracking on x86_64.
