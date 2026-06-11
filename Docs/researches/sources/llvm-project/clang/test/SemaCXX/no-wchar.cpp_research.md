# Research: sources/llvm-project/clang/test/SemaCXX/no-wchar.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-wchar.cpp`
Tests `-fno-wchar` on Win32 targets: builtin `wchar_t` must be unknown, user typedef recovery must still allow wide string typing and subsequent diagnostics. Important probes are string-literal conversions, conditional expressions, and constness with `wchar_t` aliases. Integration is token/type setup for `wchar_t` plus C++ string-literal qualification rules.
