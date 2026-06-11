# Research: sources/llvm-project/clang/test/CodeGen/2009-07-15-pad-wchar_t-array.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-07-15-pad-wchar_t-array.c`
Purpose: checks local fixed-size `wchar_t` array initialization from `L"\0"` pads correctly. Important code is `wchar_t _sqlState[6] = { L"\0" };`; integration is wide-char array zero fill.
