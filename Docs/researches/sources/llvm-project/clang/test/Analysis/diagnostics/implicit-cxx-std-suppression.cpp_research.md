# Research: sources/llvm-project/clang/test/Analysis/diagnostics/implicit-cxx-std-suppression.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/implicit-cxx-std-suppression.cpp`
No-diagnostic suite for implicitly suppressed standard-library internals under different `c++-stdlib-inlining` settings. It covers `std::list`, `basic_string`, `shared_ptr`, and `__independent_bits_engine`, proving modeled/suppressed stdlib operations do not leak warnings.
