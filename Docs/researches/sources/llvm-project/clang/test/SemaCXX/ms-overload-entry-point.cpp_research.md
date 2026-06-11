# Research: sources/llvm-project/clang/test/SemaCXX/ms-overload-entry-point.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-overload-entry-point.cpp`
- `Purpose / integration`: Ensures Windows entry-point names (`wmain`, `WinMain`, `wWinMain`) obey special restrictions and conflict rules.
- `Key points`: `wmain` cannot be a template; anonymous-namespace `WinMain` overloads are tolerated locally; `wWinMain` overloading conflicts; explicit template calls to `wmain<T>()` fail normally. This is a frontend policy check for platform entry symbols.
