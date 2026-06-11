# Research: sources/llvm-project/clang/test/Frontend/sycl-aux-triple.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/sycl-aux-triple.cpp`
Purpose: checks how `-aux-triple` influences predefined macros for SYCL device mode. `__x86_64__` should be absent normally and present under `-fsycl-is-device`.
