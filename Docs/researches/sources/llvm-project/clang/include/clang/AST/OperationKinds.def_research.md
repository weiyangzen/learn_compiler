# Research: sources/llvm-project/clang/include/clang/AST/OperationKinds.def

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/OperationKinds.def`
Macro-driven operation inventory for AST cast, unary, and binary operator kinds. `CAST_OPERATION`, `BINARY_OPERATION`, and `UNARY_OPERATION` are overridable inclusion hooks; this file is data, not a normal header API. It centralizes canonical spellings and many semantic distinctions, including ARC, OpenCL, fixed-point, matrix, HLSL, and coroutine-related operations. Main integration risk is sync drift: comments explicitly require matching updates in visitors and libclang enums when adding operators.
