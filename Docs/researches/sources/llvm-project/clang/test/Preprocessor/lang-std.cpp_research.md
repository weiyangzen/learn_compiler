# Research: sources/llvm-project/clang/test/Preprocessor/lang-std.cpp

Source group: `group-006026-0ed4b7b61728`
Grouped report: `Docs/researches/groups/group-006026-0ed4b7b61728_research.md`

## `sources/llvm-project/clang/test/Preprocessor/lang-std.cpp`
- Purpose: tests default and explicit C++ language standard macro values, including CUDA and HIP parity.
- Important configuration: `%clang_cc1 -dM -E` on C++, CUDA, and HIP, then `grep __cplusplus` and `diff`; explicit checks for `c++98`, `c++14`, `c++17`.
- Integration role / risks / study notes: guards that non-hosted C++-like frontends inherit the same default standard policy as plain C++; risk is any driver/frontend-specific default-standard divergence.
