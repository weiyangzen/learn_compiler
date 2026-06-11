# Research: sources/llvm-project/clang/test/SemaSYCL/aux-triple.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/aux-triple.cpp`
Purpose: verifies SYCL device compilation inherits host ABI type properties from `-aux-triple`. Important config: host-vs-device verification under Linux and Windows aux triples. Dependencies: SPIR-V device triple plus `-aux-triple`. Integration role: ensures `sizeof(long)` tracks host ABI rather than SPIR-V default assumptions, which matters for layout/ABI compatibility in shared types. Risks: very small test with high ABI significance. Study notes: static_asserts are the whole point.
