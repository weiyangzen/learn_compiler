# Research: sources/llvm-project/clang/test/CodeGenCXX/LoongArch/abi-lp64d-struct-inherit.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/LoongArch/abi-lp64d-struct-inherit.cpp`
LoongArch LP64D ABI regression ensuring inherited fields are classified like direct fields for register passing/return, except when virtual inheritance forces indirect handling. Key structs are `child1_int32_s` through `grandchild_6_s`; integration role is target C++ record ABI classification, with virtual inheritance and diamond inheritance as the main edge cases.
