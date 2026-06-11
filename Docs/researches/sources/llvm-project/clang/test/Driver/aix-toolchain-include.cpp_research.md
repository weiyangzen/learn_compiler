# Research: sources/llvm-project/clang/test/Driver/aix-toolchain-include.cpp

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-toolchain-include.cpp`
Purpose: verifies AIX system include path construction for C and C++, including OpenXL C++ headers, builtin includes, OpenMP headers, and `usr/include`, plus suppression under `-nostdinc`, `-nostdlibinc`, `-nobuiltininc`, and `-nostdinc++`. It also checks that `-stdlib=libstdc++` is unimplemented on AIX. Integration role: primary include-search regression test for the AIX toolchain; risk is path-layout brittleness and vendor SDK path assumptions.
