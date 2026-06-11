# Research: sources/llvm-project/clang/test/CXX/special/class.copy/implicit-move-def.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/special/class.copy/implicit-move-def.cpp`
Purpose: LLVM IR test for implicitly defined move constructors/assignments across bases, members, arrays, memcpy-eligible structs, and virtual bases. Symbols `H`, `D`, `I`, and `VirtualWithEmptyBase` are the key codegen probes. Integration/risk: generated special-member ABI/codegen correctness.
