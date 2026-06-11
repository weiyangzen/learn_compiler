# Research: sources/llvm-project/llvm/lib/IR/Globals.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/Globals.cpp`
- Purpose: implements `GlobalValue`, `GlobalObject`, `GlobalVariable`, `GlobalAlias`, and `GlobalIFunc` behaviors: ownership, linkage-sensitive queries, metadata-backed properties, alias-base resolution, and symbol/section/comdat handling.
- Important symbols: size `static_assert`s guard ABI/layout growth; `copyAttributesFrom` propagates common flags; `findBaseObject` recursively resolves aliases/constexpr casts/GEPs; `GlobalObject::canIncreaseAlignment` encodes ABI-sensitive alignment restrictions.
- Dependencies/integration: touches `Module`, `DataLayout`, `MDBuilder`, `LLVMContextImpl` side tables, `Triple`, `Comdat`, `ConstantExpr`, and profiling/sanitizer metadata.
- Risks: many properties are stored in context side tables and subclass-data bitfields; alias/base-object discovery intentionally rejects ambiguous arithmetic; section/comdat/alignment decisions are target- and ABI-sensitive, especially ELF/XCOFF cases.
- Study notes: `isDeclaration`, `canBenefitFromLocalAlias`, `getGlobalIdentifier`, `setSectionPrefix`, `getAliaseeObject`, and `GlobalVariable::setInitializer` are key entry points for IR-global semantics.
