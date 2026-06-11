# Research: sources/llvm-project/llvm/include/llvm/IR/Type.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Type.h`
- Central immutable/uniqued LLVM IR type abstraction. It defines `TypeID` (including LLVM-specific extensions like `ByteTyID` and `TypedPointerTyID`), containment metadata (`ContainedTys`, `NumContainedTys`), a large family of `is*` predicates, size/scalability queries, subtype iteration, helper accessors, and static factories for primitive, integer, byte, floating, wasm-ref, and deprecated pointer construction.
- Dependencies span ADT/support headers plus many out-of-line implementations elsewhere; integration role is the backbone of all IR typing. Important study notes: equality is pointer identity by design, sized-ness for aggregates/target-ext types is recursive, `getScalarTy` only supports integral and 32/64-bit FP C++ scalars, and `getPointerTo` is explicitly deprecated in favor of `PointerType::get`; main risk is assuming “type” means only classic LLVM primitives, since this header now also models scalable vectors, target extension types, bytes, and typed GPU pointers.
