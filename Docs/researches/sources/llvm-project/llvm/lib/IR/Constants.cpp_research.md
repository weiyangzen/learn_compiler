# Research: sources/llvm-project/llvm/lib/IR/Constants.cpp

Source group: `group-006346-0470cd8178ac`
Grouped report: `Docs/researches/groups/group-006346-0470cd8178ac_research.md`

## `sources/llvm-project/llvm/lib/IR/Constants.cpp`

- Purpose: core implementation of LLVM IR constant objects and constant-expression factories. This file owns canonical creation, uniquing, folding, destruction, operand-rewrite behavior, relocation queries, and splat/aggregate handling for most `Constant*` subclasses.
- Important symbols/configuration:
  - Hidden migration flags: `UseConstantIntForFixedLengthSplat`, `UseConstantIntForScalableSplat`, `UseConstantPtrNullForFixedLengthSplat`, `UseConstantPtrNullForScalableSplat`. These change whether vector splats are represented as native scalar-backed constants vs aggregate/vector forms.
  - `Constant` predicates such as `isNullValue`, `isAllOnesValue`, `isNegativeZeroValue`, `isFiniteNonZeroFP`, `containsUndefOrPoisonElement`, `containsConstantExpression`, `isManifestConstant`, `toConstantRange`.
  - Factory/canonicalization paths: `Constant::getNullValue`, `getIntegerValue`, `getAllOnesValue`, `ConstantVector::get/getSplat`, `ConstantArray::get/getImpl`, `ConstantStruct::get`, `ConstantDataSequential::getImpl`.
  - Lifetime/uniquing hooks: `destroyConstant`, `deleteConstant`, subclass `destroyConstantImpl`, `handleOperandChangeImpl`.
  - Constant-expression builders: `ConstantExpr::getCast`, `getGetElementPtr`, `getInsertElement`, `getShuffleVector`, `getAdd/getSub/getXor`, plus identity/absorber helpers.
  - Special constant classes handled here: `BlockAddress`, `DSOLocalEquivalent`, `NoCFIValue`, `ConstantPtrAuth`, `ConstantPointerNull`, `ConstantTargetNone`, `UndefValue`, `PoisonValue`.
- Dependencies:
  - Heavy use of `LLVMContextImpl` caches/pools for uniquing.
  - Constant folding helpers from `llvm/IR/ConstantFold.h`.
  - IR type hierarchy from `DerivedTypes.h`, `Instructions.h`, `Operator.h`, `PatternMatch.h`.
  - ABI/codegen-relevant classes: `GlobalValue`, `BlockAddress`, `DataLayout`-sensitive `ConstantPtrAuth`.
- Integration role:
  - This is the concrete backend for APIs declared in `Constants.h`; almost every IR producer or transformation that creates constants routes through this file.
  - It mediates canonical IR encoding decisions, especially for vector splats, null/zero forms, constant data packing, and constant-expression uniquing.
  - It also preserves referential integrity when constants are RAUW’d or recursively deleted.
- Risks:
  - Representation flags can change observable constant kinds, which may affect passes that pattern-match specific forms.
  - Scalable vectors are only partially supported in element-wise helpers; several paths explicitly return `nullptr` or avoid iteration.
  - `UndefValue` vs `PoisonValue` semantics are subtle and mixed into splat, aggregate, and dead-user cleanup logic.
  - `ConstantDataSequential` stores raw bytes in host byte order; consumers must respect accessor APIs rather than assume portable layout.
  - `ConstantExpr` support is intentionally limited to a subset of ops; unsupported arithmetic/casts must become instructions.
  - `ConstantPtrAuth::isKnownCompatibleWith` relies on structural matching plus `DataLayout` offset stripping; pointer-auth compatibility is easy to misread.
- Study notes:
  - Read this in layers: `Constant` predicates/factories, aggregate/vector canonicalization, constant-expression creation, then operand-change/destruction.
  - The main design pattern is “fold if possible, otherwise unique in `LLVMContextImpl`”.
  - `ConstantDataArray/Vector` are the compact packed forms; `ConstantArray/Vector` are fallback structural forms.
  - `getSplatValue` and `ConstantVector::getSplat` are central for understanding LLVM’s evolving vector-constant representation.
