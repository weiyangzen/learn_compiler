# Research: sources/llvm-project/clang/test/Analysis/cxx-method-names.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-method-names.cpp`
Negative test for name-based checker matching. Methods named `system`, `malloc`, `free`, `fopen`, `feof`, and `open` on a C++ class must not trigger Unix/taint/osx checkers just because their names match C APIs.
