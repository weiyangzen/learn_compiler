# Research: sources/llvm-project/clang/test/CodeGen/xcore-abi.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xcore-abi.cpp`
C++ companion to the XCore ABI test, mainly checking that C++ constants are not forced into `.cp.rodata` and that a destructor-bearing object does not trigger the historical null `VarDecl*` crash. Integration role is target-specific global emission logic under C++ semantics.
