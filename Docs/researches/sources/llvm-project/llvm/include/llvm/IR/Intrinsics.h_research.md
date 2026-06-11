# Research: sources/llvm-project/llvm/include/llvm/IR/Intrinsics.h

Source group: `group-006205-62d8901f9685`
Grouped report: `Docs/researches/groups/group-006205-62d8901f9685_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Intrinsics.h`
- Purpose: Exposes the public API for intrinsic identification, naming, declaration lookup/insertion, type construction, attribute lookup, signature validation, and remangling of overloaded intrinsic declarations.
- Important symbols/configuration: `Intrinsic::ID` is an opaque `unsigned`; `IndependentIntrinsics` is populated from generated `IntrinsicEnums.inc`; key APIs are `getName`, `getBaseName`, `getType`, `isOverloaded`, `getAttributes`, `getFnAttributes`, `getOrInsertDeclaration`, `getDeclarationIfExists`, builtin-to-intrinsic mapping helpers, constrained-FP queries, and signature validation/remangling functions.
- Dependencies: Depends on generated enum data, LLVM IR forward declarations (`Type`, `FunctionType`, `Function`, `Module`, `LLVMContext`), attribute classes, `ArrayRef`, `ElementCount`, `raw_ostream`, and `Constant`; it is the narrow API layer above TableGen-generated intrinsic metadata.
- Integration role: This is the canonical interface used by the parser, verifier, IR builders, optimizers, and bitcode/text readers to turn an intrinsic ID into a function signature, name mangling, and attribute set, or to recover an intrinsic ID from a name.
- Risks: Overload/type-signature handling is compact but brittle: `IITDescriptor` packs overload index and kind into bit fields, assumes limits like 32 overload slots and 8 `AnyKind` values, and relies on exact agreement with generated tables; name-based remangling can rename conflicting globals, which matters for tools that synthesize or rewrite declarations.
- Study notes: Focus on `IITDescriptor` and `getIntrinsicInfoTableEntries` to understand how LLVM represents intrinsic signatures generically; the other major concept is overloaded declaration synthesis, where name mangling, function type construction, and attribute lookup all have to agree.
