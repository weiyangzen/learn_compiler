# Research: sources/llvm-project/clang/include/clang/CIR/Interfaces/CIROpInterfaces.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Interfaces/CIROpInterfaces.h`
Purpose: public include for generated CIR operation interfaces. Important symbols: generated `CIROpInterfaces.h.inc` and dependencies needed by interface methods, including Clang mangling/AST types and CIR enums. Dependencies: MLIR op/value/call interfaces plus Clang AST/mangling headers. Integration role: base include for ops that implement common CIR call/global/binary/unary behavior. Risks/study notes: header pulls in nontrivial Clang dependencies because some interface methods reference AST and linkage types directly.
