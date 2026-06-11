# Research: sources/llvm-project/clang/test/SemaCXX/ms-wchar.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-wchar.cpp`
- `Purpose / integration`: MS extension test for `__wchar_t` being synonymous with `wchar_t`, plus wide-string initialization rules.
- `Key points`: Redeclaring `f` with `wchar_t` and `__wchar_t` is accepted; wide-char variables/arrays initialize correctly; `unsigned short[] = L"...";` and scalar-to-array initializations are rejected. Small dialect-compatibility check.
