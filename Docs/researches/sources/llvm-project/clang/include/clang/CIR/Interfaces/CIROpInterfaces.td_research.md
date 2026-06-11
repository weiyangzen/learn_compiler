# Research: sources/llvm-project/clang/include/clang/CIR/Interfaces/CIROpInterfaces.td

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Interfaces/CIROpInterfaces.td`
Purpose: declarative op interfaces for common CIR operation families. Important symbols: `CIRCallOpInterface` abstraction over call operands/nothrow/side effects; `CIRGlobalValueInterface` with extensive linkage/visibility/section/alias helpers; `CIR_BinaryOpInterface`; `CIR_UnaryOpInterface`. Dependencies: MLIR symbol/call interfaces and CIR linkage helpers from `CIROpsEnums.h`. Integration role: removes duplicated method boilerplate across many CIR ops and centralizes semantic helpers around globals/calls/arithmetic forms. Risks/study notes: default implementations assume conventional accessor names (`getLinkage`, `setDsoLocal`, `getLhs`, etc.); implementers must match that shape. `hasComdat` simply checks `getComdat()`, so attribute nullability semantics matter.
