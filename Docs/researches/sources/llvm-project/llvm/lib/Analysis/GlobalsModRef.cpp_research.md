# Research: sources/llvm-project/llvm/lib/Analysis/GlobalsModRef.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/GlobalsModRef.cpp`
- Purpose: module-level alias/mod-ref analysis specialized for non-address-taken globals and “indirect globals” that own noalias heap memory; also derives per-function memory effects by propagating facts over the call graph.
- Important symbols/config:
  - CLI knob: `EnableUnsafeGlobalsModRefAliasResults` allows extra `NoAlias` answers that are explicitly documented as potentially non-conservative.
  - `GlobalsAAResult::FunctionInfo` packs general `ModRefInfo`, a `MayReadAnyGlobal` bit, and optional per-global overrides into a `PointerIntPair`.
  - Main analysis stages: `AnalyzeGlobals`, `AnalyzeUsesOfPointer`, `AnalyzeIndirectGlobalMemory`, `CollectSCCMembership`, `AnalyzeCallGraph`.
  - Query entry points: `alias`, `getMemoryEffects`, `getModRefInfo`, `getModRefInfoForArgument`.
- Dependencies:
  - `CallGraph`, SCC traversal, `TargetLibraryInfo`, `MemoryBuiltins::getFreedOperand`, `ValueTracking` (`getUnderlyingObject[s]`, `NullPointerIsDefined`, `isNoAliasCall`), `DataLayout`.
  - Callback-based invalidation/cleanup through `DeletionCallbackHandle`.
- Integration role:
  - `GlobalsAA::run` builds the analysis result for the new PM.
  - `RecomputeGlobalsAAPass` refreshes cached state in-place after IR changes.
  - Legacy PM compatibility is preserved through `GlobalsAAWrapperPass`.
- Risks/quirks visible here:
  - Precision depends heavily on escape analysis shape; many unfamiliar uses immediately fall back to “unknown”.
  - `isNonEscapingGlobalNoAlias` and its helper recurse only to depth 4 through loads/selects/PHIs, so some provable cases are intentionally dropped.
  - The unsafe alias flag can return `NoAlias` for asymmetric cases the comments call out as historically useful but not fully conservative.
- Study notes:
  - Distinguishes direct non-address-taken globals from “indirect globals” whose loaded/stored pointer memory can also be disambiguated.
  - Call graph propagation is SCC-based and bottom-up; if an SCC “knows nothing”, all function summaries for that SCC are discarded.
  - Per-function summaries are saturated toward generic `ModRef`, and then removed entirely when no useful precision remains.
