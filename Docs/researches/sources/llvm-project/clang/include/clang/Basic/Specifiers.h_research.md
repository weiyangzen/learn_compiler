# Research: sources/llvm-project/clang/include/clang/Basic/Specifiers.h

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Specifiers.h`
- Purpose: large enum/utility header for declaration/type syntax and semantic categories: type-specifier kinds, access/storage/calling conventions, value/object categories, template specialization kinds, nullability, parameter ABI, MS inheritance model, and more.
- Dependencies/integration/risk: includes generated trait/type lists (`TransformTypeTraits.def`, OpenCL/HLSL defs) and is broadly shared across parser, AST, sema, and codegen. Risk is semantic centrality: enum changes ripple widely, several helpers rely on exhaustive switches and `llvm_unreachable`, and some values are explicitly ABI-facing (`CallingConv`, `ParameterABI`, `NullabilityKind`).
