# Research: sources/llvm-project/clang/test/Analysis/getline-cpp.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/getline-cpp.cpp`
- Purpose: ensures the Malloc/Unix modeling for POSIX `getline` does not collide with C++ `std::getline`.
- Important symbols: `std::string`, `std::getline(std::cin, ...)`.
- Integration/risk notes: expected-no-diagnostics; this is a namespace/signature disambiguation regression.
