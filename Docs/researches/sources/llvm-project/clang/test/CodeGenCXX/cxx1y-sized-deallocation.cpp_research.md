# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-sized-deallocation.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-sized-deallocation.cpp`
Purpose: checks when sized global/class delete overloads are selected in C++11 with `-fsized-deallocation` and in C++14 by default. Important symbols are template `del<T>()`, classes `A`..`F`, and the `CHECK`/`CHECK-UNSIZED` prefixes asserting calls to `_ZdlPvm`, `_ZdaPvm`, or unsized/class-specific forms. Integration role: this exercises delete-expression semantic selection plus ABI-visible call signatures; risks are size computation for arrays, virtual dtor paths, and interaction with class-local delete overloads.
