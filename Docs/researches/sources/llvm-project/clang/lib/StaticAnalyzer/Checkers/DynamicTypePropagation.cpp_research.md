# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DynamicTypePropagation.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DynamicTypePropagation.cpp`
- Purpose: mixed modeling/reporting backend that propagates dynamic type information for C++/ObjC flows and also powers ObjC generics checking.
- Important symbols: `REGISTER_MAP_WITH_PROGRAMSTATE(MostSpecializedTypeArgsMap, SymbolRef, const ObjCObjectPointerType *)`; checker family hooks include calls, casts, `CXXNewExpr`, dead-symbol cleanup, and ObjC message pre/post hooks; frontend `ObjCGenericsChecker` is optional while backend registration can happen independently.
- Dependencies: heavy use of dynamic type APIs (`setDynamicTypeInfo`, `getClassObjectDynamicTypeInfo`, `removeDeadTypes`), ObjC substitution APIs (`substObjCTypeArgs`, `getObjCSubstitutions`), parent maps, and call-event subclasses.
- Integration role: records fixed dynamic type during base ctors/dtors, infers return types for `alloc/new/init`, propagates more precise ObjC types across implicit casts, tracks specialized generic args in `MostSpecializedTypeArgsMap`, validates generic method arguments/returns, and reports incompatible conversions with `GenericsBugVisitor`.
- Risks: logic is specialized and assumption-heavy. Comments explicitly note incomplete case handling in `storeWhenMoreInformative()`, duplicated information between dynamic-type maps, and intentional suppression on explicit casts. Many paths only apply to ObjC `CK_BitCast` conversions or invariant type parameters.
- Study notes: `inferReceiverType()` is central for class-object and related-result reasoning; `findMethodDecl()` effectively “devirtualizes” ObjC lookup toward the tracked type; `registerDynamicTypePropagation()` exists so other checkers can rely on the backend without enabling the generics frontend.
