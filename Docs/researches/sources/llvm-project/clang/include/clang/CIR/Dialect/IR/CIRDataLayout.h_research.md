# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDataLayout.h

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDataLayout.h`
- Purpose: LLVM-like convenience wrapper over MLIR DLTI/data-layout queries for CIR types.
- Important symbols/config: `cir::CIRDataLayout`, cached `bigEndian`, `programAddrSpace`, public `mlir::DataLayout layout`, size/alignment helpers (`getABITypeAlign`, `getTypeStoreSize`, `getTypeAllocSize`, `getTypeSizeInBits`, `getIntPtrType`, `typeSizeEqualsStoreSize`).
- Dependencies: MLIR DLTI/data-layout APIs, `mlir::ModuleOp`, and CIR types.
- Integration role: allows CIR codegen/lowering code to ask familiar LLVM-style layout questions while running on CIR/MLIR types.
- Risks: comments explicitly say this is minimal and growing; callers expecting full LLVM DataLayout parity may hit missing behavior. Correctness depends on `reset()` interpreting module layout specs accurately.
- Study notes: this is an adapter layer, not the authoritative layout engine. Use it when porting LLVM-style logic into CIR.
