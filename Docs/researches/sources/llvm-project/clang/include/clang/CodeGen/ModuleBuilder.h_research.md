# Research: sources/llvm-project/clang/include/clang/CodeGen/ModuleBuilder.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CodeGen/ModuleBuilder.h`
Purpose: public AST-to-LLVM module builder interface. Important symbols: abstract `CodeGenerator`, module/debug info accessors, mangling/global-address queries, `StartModule`, `CreateLLVMCodeGen` overloads, and `DemangleTrapReasonInDebugInfo`. Dependencies: AST consumer, LLVM module/context/constants, compiler and options types. Integration role: the primary API used by frontend actions and external tools embedding Clang codegen. Risks/study notes: `ReleaseModule` makes most further methods illegal; `IRGenFinished` guards against post-TU plugin-triggered deserialization generating stray IR.
