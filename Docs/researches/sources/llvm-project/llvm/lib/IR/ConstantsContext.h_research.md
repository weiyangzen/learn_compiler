# Research: sources/llvm-project/llvm/lib/IR/ConstantsContext.h

Source group: `group-006346-0470cd8178ac`
Grouped report: `Docs/researches/groups/group-006346-0470cd8178ac_research.md`

## `sources/llvm-project/llvm/lib/IR/ConstantsContext.h`

- Purpose: private support header for constant uniquing internals in `LLVMContextImpl`. It defines hidden `ConstantExpr` subclasses, key types for uniquing, and the generic `ConstantUniqueMap` used by `Constants.cpp`.
- Important symbols/configuration:
  - Hidden expression node classes: `CastConstantExpr`, `BinaryConstantExpr`, `ExtractElementConstantExpr`, `InsertElementConstantExpr`, `ShuffleVectorConstantExpr`, `GetElementPtrConstantExpr`.
  - Uniquing key types: `ConstantAggrKeyType`, `InlineAsmKeyType`, `ConstantExprKeyType`, `ConstantPtrAuthKeyType`.
  - `ConstantInfo<>` specializations map each constant class to its key type and type-class discriminator.
  - `ConstantUniqueMap<ConstantClass>` provides `getOrCreate`, `remove`, `replaceOperandsInPlace`, and `freeConstants`.
  - `ConstantExprKeyType` includes opcode, `SubclassOptionalData`, operands, shuffle mask, GEP source element type, and optional `ConstantRange` in-range metadata.
- Dependencies:
  - DenseSet/DenseMap hashing and operand-traits infrastructure.
  - IR instruction/type APIs to validate and reconstruct hidden constant-expression nodes.
  - `ConstantRange` and GEP metadata flow are embedded in keys, so constant-expression uniquing depends on more than just operands.
- Integration role:
  - This file is the storage/identity layer behind the public constant factories in `Constants.cpp`.
  - It ensures structurally identical constants are singletons per context and supports in-place operand rewrites without losing uniqueness.
  - `GetElementPtrConstantExpr` is notable because it preserves extra semantic state (`SrcElementTy`, result element type, `InRange`) that plain operands do not encode.
- Risks:
  - `ConstantExprKeyType::getHash()` hashes opcode, flags, operands, shuffle mask, and explicit type, but not `InRange`; equality checks `InRange`, so collisions are safe but may increase lookup cost.
  - `replaceOperandsInPlace` mutates existing uniqued nodes after temporarily removing them from the set; correctness depends on callers supplying accurate `NumUpdated`/`OperandNo`.
  - The hidden subclasses are tightly coupled to opcode categories; adding new constant-expression forms requires touching both keying and creation logic.
- Study notes:
  - Treat this as the “object identity” half of constants, with `Constants.cpp` as the “semantic behavior” half.
  - `ConstantUniqueMap` is the main reusable abstraction: key extraction, one-time hashing, singleton lookup, and mutation-aware re-insertion.
  - `GetElementPtrConstantExpr` deserves special attention because GEP constants carry extra type/range state beyond ordinary operand tuples.
