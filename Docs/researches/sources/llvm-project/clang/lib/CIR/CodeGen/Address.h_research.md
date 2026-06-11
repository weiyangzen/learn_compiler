# Research: sources/llvm-project/clang/lib/CIR/CodeGen/Address.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/Address.h`
- Purpose: Defines `clang::CIRGen::Address`, a typed CIR pointer wrapper carrying alignment and a known-nonnull bit.
- Important symbols/configuration: Core state is `PointerIntPair<mlir::Value,1,bool>`, `elementType`, and `CharUnits alignment`; key APIs include `withPointer`, `withAlignment`, `withElementType`, `emitRawPointer`, `getUnderlyingAllocaOp`, and `setKnownNonNull`.
- Dependencies/integration: Sits at the center of CIR codegen memory operations, relying on MLIR `Value`/types, CIR pointer/allocation/cast ops, and Clang `CharUnits`.
- Risks/study notes: Constructor asserts that the pointer’s pointee type matches `elementType`, so type consistency is enforced aggressively; `getUnderlyingAllocaOp()` intentionally peels only alloca-preserving casts; pointer-auth support is explicitly unimplemented via `MissingFeatures`.
