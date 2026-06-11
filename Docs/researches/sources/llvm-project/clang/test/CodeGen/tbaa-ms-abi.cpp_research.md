# Research: sources/llvm-project/clang/test/CodeGen/tbaa-ms-abi.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-ms-abi.cpp`
Purpose: regression test that TBAA works under the Microsoft C++ ABI and does not choke on MS-mangled type names. `StructB::StructB` assigns inherited virtual-base member `a = 42`, and the store should carry `StructA`/`int` metadata. Risk is crashes or malformed tags when RTTI-style names are used.
