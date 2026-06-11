# Research: sources/llvm-project/clang/test/Driver/driverkit-exceptions.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/driverkit-exceptions.cpp`
Purpose: verifies DriverKit does not enable exceptions by default but honors user `-fexceptions`. Role: default language-feature policy. Risk: accidental enablement changes ABI/runtime expectations.
