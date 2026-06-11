# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeFunctionSig.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeFunctionSig.h`
Native representation of function-signature types for both free procedures and member functions. Important pieces are the `initialize()` hook, the tagged union of `ProcedureRecord`/`MemberFunctionRecord`, cached `ClassParentId`, `Index`, parsed `ArgList`, and `IsMemberFunction`; `initializeArgList` suggests post-construction type-collection work. Dependencies include CodeView procedure/member-function/arg-list records and `NativeRawSymbol`; integration-wise it is the source for function signature child argument symbols. Risk/study note: union lifetime management and delayed initialization are the main hazards.
