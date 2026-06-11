# Research: sources/llvm-project/clang/lib/CodeGen/CGBuilder.h

Source group: `group-004872-8726e0d98dcd`
Grouped report: `Docs/researches/groups/group-004872-8726e0d98dcd_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGBuilder.h`

**Purpose.** Defines `CGBuilderTy`, Clang’s `llvm::IRBuilder` wrapper that preserves alignment, element type, non-nullness, and related address metadata through IR construction. It gives codegen paths a safer, target-aware API over raw LLVM pointer operations.

**Important symbols and configuration.**
- `CGBuilderInserter`: redirects instruction insertion through `CodeGenFunction::InsertHelper`, ensuring metadata and codegen-side bookkeeping are attached consistently.
- `CGBuilderTy`: extends `IRBuilder` with `Address`-aware helpers for loads/stores, GEPs, casts, memcpy/memmove/memset, atomics, and debug-preserving access operations.
- Key APIs used by block codegen include `CreateLoad(Address)`, `CreateStore(..., Address)`, `CreateStructGEP`, `CreateConstArrayGEP`, `CreateConstInBoundsGEP`, `CreatePointerBitCastOrAddrSpaceCast`, and `CreateMemCpy`.
- The builder keeps a `CodeGenTypeCache` reference so integer/pointer sizes and alignments come from the current target `DataLayout`.

**Dependencies.**
- Depends on `Address`, `CodeGenModule`, `CodeGenFunction`, LLVM IRBuilder/DataLayout/GEP helpers, and Clang `CharUnits`.
- `CGBlocks.cpp` relies on it heavily for field projection and aligned load/store correctness.

**Integration role.**
- This header is foundational infrastructure rather than blocks-specific logic, but it materially shapes how block lowering is written: block code can manipulate `Address` values instead of constantly recomputing offsets and alignments.
- It is one of the key abstractions keeping Clang codegen target-correct while still emitting ordinary LLVM IR.

**Risks.**
- Wrong element type or alignment propagation here would cause broad silent miscompilation across codegen, not just blocks.
- Some helpers intentionally hide raw LLVM APIs; callers that bypass them can lose address metadata and produce inconsistent IR.
- Methods that force raw pointers when offsets exist (`emitRawPointer`, casts) are subtle and require care around address spaces and pointer authentication metadata.

**Study notes.**
- Understand `Address`-aware `CreateStructGEP` and `CreateLoad` first; those are the most common primitives in `CGBlocks.cpp`.
- This file is best read as infrastructure for preserving layout invariants from AST lowering into LLVM IR.
