# Research: sources/llvm-project/clang/test/SemaCXX/range-for-lifetime-cxx23.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/range-for-lifetime-cxx23.cpp`
Positive C++23 test that range-for over a temporary subobject (`getData()[0]`) does not trigger dangling diagnostics. Minimal local `std::vector` and `std::string` stand-ins make the lifetime rule explicit without library dependencies. Integration role is lifetime analysis / warning suppression for the C++23 range-for model; study note is that this is policy coverage, not container semantics coverage.
