# Research: sources/llvm-project/clang/lib/CodeGen/ABIInfoImpl.cpp

Source group: `group-004870-f1a4ba5c6b3f`
Grouped report: `Docs/researches/groups/group-004870-f1a4ba5c6b3f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ABIInfoImpl.cpp`
- Purpose: implements the generic/default ABI classifier and a large set of reusable CodeGen ABI utilities.
- Important symbols: `DefaultABIInfo::classifyArgumentType`, `classifyReturnType`, `computeInfo`, `EmitVAArg`; utility functions like `isAggregateTypeForABI`, `getRecordArgABI`, `useFirstFieldIfTransparentUnion`, `emitVoidPtrVAArg`, `EmitVAArgInstr`, `isEmptyRecord`, and `isSingleElementStruct`.
- Dependencies: `ABIInfoImpl.h`, `CodeGenFunction`, `CGCXXABI`, AST layout/type inspection, and LLVM IRBuilder helpers.
- Integration role: provides the fallback ABI policy used by many targets, plus shared helper logic for struct/union classification, transparent unions, varargs handling, empty-record checks, and SIMD-record detection.
- Risks: the generic `EmitVAArgInstr` path asserts against several ABIArgInfo forms and explicitly cannot handle some ABI-impacting byval cases; it is only safe for the limited direct/extend/indirect patterns it expects.
- Study notes: this file is the practical companion to `ABIInfo.h`: it shows the default decision tree for passing aggregates indirectly, extending promotable integers, and delegating C++-specific record decisions back into `CGCXXABI`.
