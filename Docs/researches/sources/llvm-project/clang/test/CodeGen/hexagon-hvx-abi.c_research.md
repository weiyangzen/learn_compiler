# Research: sources/llvm-project/clang/test/CodeGen/hexagon-hvx-abi.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-hvx-abi.c`
Purpose: validates ABI lowering of HVX vector and vector-pair types parameterized by `__HVX_LENGTH__`. Symbols are typedefs `HVX_Vector`, `HVX_VectorPair` and functions `foo` and `bar`; checks compare 64B versus 128B feature modes by inspecting IR vector widths in function signatures. Dependencies are Hexagon target features `+hvxv66` and `+hvx-length{64,128}b`. Integration role is ABI signature correctness for binary interfaces using HVX types.
