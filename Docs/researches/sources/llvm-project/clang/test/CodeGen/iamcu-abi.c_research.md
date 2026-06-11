# Research: sources/llvm-project/clang/test/CodeGen/iamcu-abi.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/iamcu-abi.c`
Purpose: validates basic data layout and local stack alignment under the `i386-pc-elfiamcu` ABI. Symbols are `food`, `fooll`, `fooull`, `foold`, and test functions `testdouble`, `testlonglong`, `testunsignedlonglong`, `testlongdouble`; checks focus on target datalayout/triple and 4-byte stack alignment for wide scalars. Dependencies are IAMCU ABI lowering and long-double mapping to `double`. Integration role is ABI signature/storage correctness.
