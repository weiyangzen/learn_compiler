# Research: sources/llvm-project/llvm/lib/IR/Type.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/Type.cpp`
Purpose: main implementation of LLVM IR type system operations and type uniquing.

Important symbols/configuration:
- Primitive type factories: `Type::getVoidTy`, `getIntNTy`, `getByteNTy`, `getPointerTo`, etc.
- Query logic: `isScalableTy`, `containsNonGlobalTargetExtType`, `containsNonLocalTargetExtType`, `getPrimitiveSizeInBits`, `canLosslesslyBitCastTo`, `isFirstClassType`, `isEmptyTy`.
- `IntegerType::get`, `ByteType::get`: uniqued non-primitive scalar types.
- `FunctionType::get`: uniqued function type factory with return/argument validation.
- `StructType`: supports literal vs named structs, body setting, recursion checks, name interning, sized/scalable-target-ext caching.
- `ArrayType`, `VectorType`, `FixedVectorType`, `ScalableVectorType`, `PointerType`: uniqued derived types and validity checks.
- `TargetExtType`: extensible target-defined type with parameter validation and property/layout derivation.
- Special target-ext handling in `getTargetTypeInfo` for SPIR-V, AArch64 SVE, RISC-V tuple, DirectX, AMDGPU, and test-only vector-element type.

Dependencies:
- `LLVMContextImpl` for all type uniquing tables and allocation.
- APFloat/APInt semantics, `TypeSize`, RISCV target parser constants.
- Many derived type classes and target-extension conventions.

Integration role:
- Core IR canonicalization layer: every type constructor interns into context-owned storage.
- Encodes legality rules used throughout IR building, verification, codegen interfaces, and target extension support.
- Connects target extension names to LLVM-level layout/properties such as `CanBeGlobal`, `CanBeLocal`, `CanBeVectorElement`, `IsTokenLike`.

Risks:
- Multiple caches are memoized in subclass bits; any mutation paths must preserve those invariants.
- `StructType::setName` may rename on collisions, so requested names are not guaranteed exact.
- Pointer model is mixed: opaque `PointerType` is primary, while `TypedPointerType` still exists separately; many helpers explicitly reject typed pointers as values.
- Target extension semantics are string-name driven; incorrect names/parameter shapes cause runtime errors or default-to-void layout behavior.

Study notes:
- The most important architectural point is context-level uniquing plus subclass-bit memoization.
- `ByteType` is nonstandard compared to upstream historical LLVM mental models; treat it as a first-class scalar family parallel to integers in this tree.
- `TargetExtType` is where target-specific IR surface area enters the generic type system.
