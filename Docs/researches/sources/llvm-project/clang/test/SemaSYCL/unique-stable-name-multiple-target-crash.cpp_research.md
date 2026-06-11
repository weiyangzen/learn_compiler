# Research: sources/llvm-project/clang/test/SemaSYCL/unique-stable-name-multiple-target-crash.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/unique-stable-name-multiple-target-crash.cpp`
Crash regression for `__builtin_sycl_unique_stable_name` when `%clang_cc1` is invoked with the same source twice on device mode. The minimal kernel template, lambda nesting, and `Empty` class are only scaffolding; the real dependency is ASTContext lifetime handling inside SYCL filtering. Its integration role is stability rather than diagnostics, and the risk being guarded is stale cached state across multiple input files in a single invocation.
