# Research: sources/llvm-project/clang/include/clang/CodeGen/CGFunctionInfo.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CodeGen/CGFunctionInfo.h`
Purpose: core ABI metadata model for function returns/arguments in Clang codegen. Important symbols: `ABIArgInfo` with many passing modes (`Direct`, `Extend`, `Indirect`, `Expand`, `CoerceAndExpand`, `InAlloca`, etc.), `RequiredArgs`, `CGFunctionInfoArgInfo`, and `CGFunctionInfo` with calling-convention, variadic, ext-param, inalloca, and profiling support. Dependencies: Clang AST canonical/function types, LLVM IR types, FoldingSet, TrailingObjects. Integration role: foundational ABI contract object used by codegen and helpers like `CodeGenABITypes` and `SwiftCallingConv`. Risks/study notes: this file encodes lots of subtle ABI invariants in bitfields and factory methods; misuse of `ABIArgInfo` kind-specific accessors is assert-heavy. `Profile` identity excludes some derived state like `ArgStruct`, so consumers must understand what is canonicalized versus computed later.
