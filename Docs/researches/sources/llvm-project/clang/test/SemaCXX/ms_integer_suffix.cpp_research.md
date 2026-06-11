# Research: sources/llvm-project/clang/test/SemaCXX/ms_integer_suffix.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms_integer_suffix.cpp`
- `Purpose / integration`: Positive test for MS integer literal suffixes like `i8`, `i16`, `i32`, `i64`.
- `Key points`: `static_assert(sizeof(0i8) == __SIZEOF_INT8__)` etc. validate type sizing; overload resolution between `char` and `signed char` shows the chosen type for `0i8`. Useful as a concise feature reference.
