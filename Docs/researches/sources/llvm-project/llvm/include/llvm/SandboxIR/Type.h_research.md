# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Type.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Type.h`
Purpose: thin immutable SandboxIR wrapper over `llvm::Type` plus selected derived-type factories.

Important symbols/configuration: `Type` stores `llvm::Type *LLVMTy` and `Context &Ctx`; it exposes a broad set of LLVM type predicates and size queries, static factories for common integers/bytes/floats, plus conversions between “byte” and integer types. Derived wrappers include `PointerType`, `ArrayType`, `StructType`, `VectorType`, `FixedVectorType`, `ScalableVectorType`, `FunctionType`, `IntegerType`, and `ByteType`.

Dependencies: depends on LLVM `Type`, `DerivedTypes`, `APInt`, `SmallPtrSet`, and many SandboxIR classes via friend declarations.

Integration role: gives SandboxIR code a stable type façade parallel to its value/instruction façade. Instruction `create(...)` APIs use friend access to pass `LLVMTy` directly into LLVM builders.

Risks: some APIs are incomplete (`TODO: add missing functions` appears throughout). `isSized` copies a caller-provided `Visited` set into an LLVM set; callers must provide a non-null `Visited` pointer as written. There is heavy friend-based coupling. The presence of LLVM `ByteType` wrappers indicates this branch targets LLVM with byte-type support, so portability to older LLVM assumptions may be limited.

Study notes: learn the factory helpers and vector-type helpers first; most other methods are straightforward pass-throughs.
