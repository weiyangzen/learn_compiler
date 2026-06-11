# Research: sources/libabigail/tests/data/test-lookup-syms/test0.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-lookup-syms/test0.cc`
Purpose: symbol-lookup fixture mixing C and C++ naming. `foo` is inside `extern "C"` and thus unmangled, `bar(char)` is mangled, and `main` is present; study note is that the file tests lookup across linkage styles.
