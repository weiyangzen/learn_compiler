# Research: sources/llvm-project/clang/include/clang/CIR/Interfaces/CIRTypeInterfaces.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Interfaces/CIRTypeInterfaces.h`
Purpose: public include for generated CIR type interfaces. Important symbol: generated `CIRTypeInterfaces.h.inc`. Dependencies: MLIR types and LLVM `APFloat`. Integration role: shared entry point for sized/int/FP type interface methods used across CIR type definitions and clients. Risks/study notes: actual interface contracts live in the `.td`, but this header is the canonical include other code will depend on.
