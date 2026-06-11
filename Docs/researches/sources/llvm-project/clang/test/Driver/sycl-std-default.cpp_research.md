# Research: sources/llvm-project/clang/test/Driver/sycl-std-default.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sycl-std-default.cpp`
Purpose: checks that SYCL defaults both host and device compilations to C++17, allows explicit newer standards, and rejects pre-C++17 or C language standards on both Unix-style and `clang_cl` drivers. Important signals are `-std=c++17` on `-fsycl-is-host/device` and explicit diagnostics like `SYCL requires C++17 or later`; integration role is language-mode policy for SYCL. Risk: error wording and dual-driver behavior must stay synchronized.
