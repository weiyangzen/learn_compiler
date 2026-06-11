# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-aggregate-abi.cpp

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-aggregate-abi.cpp`
This C++ ABI test covers single-float aggregates, empty members, `[[no_unique_address]]`, and base-class cases on PPC64 big- and little-endian Linux. The `pass_*` functions and two pointer call sites verify BE `sret` versus LE scalar/array return classification, especially when empty subobjects should or should not affect “float-like” status. The main risk is subtle aggregate classification drift from empty-object or endianness handling.
