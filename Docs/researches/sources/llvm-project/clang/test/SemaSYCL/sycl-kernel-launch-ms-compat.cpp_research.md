# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-launch-ms-compat.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-launch-ms-compat.cpp`
Regression test for Microsoft-compatible dependent-base lookup of `sycl_kernel_launch` when Clang synthesizes an implicit launch call for a SYCL entry point. `ok1::handler` expects only a warning under `-fms-compatibility`, while `bad1::handler` proves access control still applies when the base member template is private. The integration target is SYCL launch synthesis plus MSVC lookup extensions; the risk is silently accepting broken runtime headers or mishandling access checks in nonstandard lookup paths.
