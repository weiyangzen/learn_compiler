# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CallEvent.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CallEvent.cpp`
- Purpose: implements `CallEvent` and concrete subclasses representing symbolic calls, plus runtime-definition lookup, invalidation rules, argument binding, and call reconstruction.
- Important symbols:
  - Base helpers: `getResultType`, `hasNonZeroCallbackArg`, `hasVoidPointerToNonConstArg`, `invalidateRegions`, `getProgramPoint`, `getReturnValueUnderConstruction`.
  - Binding helpers: `processArgument`, `castArgToParamTypeIfNeeded`, `addParameterValuesToBindings`.
  - Runtime dispatch: `AnyFunctionCall::getRuntimeDefinition`, `SimpleFunctionCall::getRuntimeDefinition`, `CXXInstanceCall::getRuntimeDefinition`, `ObjCMethodCall::getRuntimeDefinition`.
  - Object-sensitive behaviors: `CXXInstanceCall::getCXXThisVal`, `getDeclForDynamicType`, `getExtraInvalidatedValues`; constructor/destructor specializations preserve or suppress invalidation differently.
  - ObjC caches: global `PrivateMethodCache` keyed by `(interface, selector, class/instance)` accelerates private/runtime lookup.
  - `CallEventManager`: factory methods `getSimpleCall`, `getCall`, `getCaller`; clears ObjC method cache in constructor.
- Dependencies: AST declarations/expressions, CFG/CFGStmtMap, `AnalysisDeclContext`, CTU (`CrossTranslationUnitContext`), dynamic type APIs, store/region/state managers, `CheckerContext`, `ExprEngine`.
- Integration role: this is the analyzer’s canonical abstraction for “a call”; checkers, inlining, invalidation, devirtualization, CTU import, and stack-frame initialization all route through here.
- Risks:
  - many heuristics are name-based (`pthread_setspecific`, CF/CG/NS patterns, `NoCopy` suffixes), so precision depends on ABI/API naming conventions.
  - global `PrivateMethodCache` is process-wide and only reset by `CallEventManager`; comments note possible concurrency/lifetime concerns.
  - some unsupported edges are documented: variadic binding, overloaded `->*`, incomplete block return typing, allocator arg modeling.
  - CTU behavior is gated by options and can silently return no runtime definition on import failure.
- Study notes: focus first on `invalidateRegions`, `getRuntimeDefinition`, and `CallEventManager::getCall/getCaller`; they define most downstream checker semantics.
