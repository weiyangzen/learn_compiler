# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-vs-float128.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-vs-float128.cpp`
- `Purpose / integration`: Tests expression ambiguity under MS compatibility when a type is convertible only to extended numeric types like `__int128` / `__float128`, which may or may not exist depending on target.
- `Key points`: `S` has constrained conversion operator template; `double d = S() + 1.0` is ambiguous on Linux/x86_64 but simply invalid on Win32 where the extended types do not exist. Study note: the test ties target feature availability to overload candidate sets.
