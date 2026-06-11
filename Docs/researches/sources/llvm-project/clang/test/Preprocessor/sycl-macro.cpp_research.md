# Research: sources/llvm-project/clang/test/Preprocessor/sycl-macro.cpp

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/sycl-macro.cpp`
Purpose: validates SYCL-related predefines. It distinguishes device vs host compilation through `__SYCL_DEVICE_ONLY__` and checks language-version macros: `CL_SYCL_LANGUAGE_VERSION 121` for 1.2.1/2017 and `SYCL_LANGUAGE_VERSION 202012` for 2020/default host/device 2020 behavior. Integration role is exposing the SYCL dialect level to headers and user code. Study note: default behavior is intentionally asymmetric between host/device-only macros and language-version macros.
