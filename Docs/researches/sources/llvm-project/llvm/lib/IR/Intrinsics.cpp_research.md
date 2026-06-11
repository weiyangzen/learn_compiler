# Research: sources/llvm-project/llvm/lib/IR/Intrinsics.cpp

Source group: `group-006351-1889786be23d`
Grouped report: `Docs/researches/groups/group-006351-1889786be23d_research.md`

## `sources/llvm-project/llvm/lib/IR/Intrinsics.cpp`
- Purpose: central implementation for LLVM intrinsic naming, type decoding, signature validation, declaration lookup/insertion, and remangling.
- Important symbols: `getMangledTypeStr()` encodes overload type suffixes; `getIntrinsicInfoTableEntries()` decodes generated IIT signature tables from `IntrinsicImpl.inc`; `DecodeFixedType()` reconstructs `Type*`; `matchIntrinsicType()` and `isSignatureValid()` enforce `.td` signature constraints, including deferred checks for forward references; `lookupIntrinsicID()` resolves names back to `Intrinsic::ID`.
- Dependencies/configuration: heavily driven by generated tables/macros from `llvm/IR/IntrinsicImpl.inc` and `ConstrainedOps.def`; depends on `Module` for unique naming of unnamed/literal overload types; integrates target-specific intrinsic headers and `TargetExtType`.
- Integration role: this is the bridge between TableGen intrinsic specs and runtime IR APIs like `Intrinsic::getType`, `getOrInsertDeclaration`, `isOverloaded`, and `remangleIntrinsicFunction`.
- Risks: logic is assertion-heavy; name stability depends on mangling rules staying in sync with type system changes; lookup and validation depend on exact generated IIT encodings; malformed forward-reference cases still have some fallback error text rather than rich diagnostics.
- Study notes: follow the pipeline `IntrinsicImpl.inc` encoding -> `DecodeIITType` -> `DecodeFixedType` / `matchIntrinsicType`; the name lookup path (`findTargetSubtable` + `lookupLLVMIntrinsicByName`) is separate from overload-type validation.
