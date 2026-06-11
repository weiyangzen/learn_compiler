# Research: sources/llvm-project/clang/test/Tooling/clang-linker-wrapper-spirv.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-linker-wrapper-spirv.cpp`
Purpose: checks OpenMP SPIR-V device-image packaging by compiling a trivial program and inspecting offloading metadata with `llvm-objdump --offloading`. The source itself is just `main`. Integration role is linker-wrapper packaging, which is ABI/toolchain relevant.
