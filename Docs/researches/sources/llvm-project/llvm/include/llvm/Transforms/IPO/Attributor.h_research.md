# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h/chunk-5b6cdf0f8bb4-00001-of-00002_research.md` |
| 2 | 262144-262610 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h/chunk-5b6cdf0f8bb4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5b6cdf0f8bb4-00001-of-00002`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h`

**Purpose:** Defines LLVM’s Attributor framework interface: an interprocedural fixpoint engine for deducing, querying, propagating, and manifesting LLVM IR attributes and related program facts. This header covers the driver (`Attributor`), IR positioning model (`IRPosition`), dependency graph, analysis cache, abstract state machinery, pass entry points, and many abstract attribute interfaces.

**Important symbols/configuration:**
- `Attributor`: owns abstract attributes, runs seeding/update/manifest/cleanup phases, records dependencies, queries AAs via `getAAFor`, schedules updates, manifests attributes, deletes/replaces IR, rewrites signatures, and coordinates call graph updates.
- `AttributorConfig`: controls module vs CGSCC behavior, function deletion, signature rewriting, liveness use, closed-world assumptions, allowed AA filtering, max fixpoint iterations, ORE remarks, IPO amendability callbacks, and indirect callee specialization.
- `IRPosition`: compact encoded representation of attribute locations: function, return, argument, call site, call site return, call site argument, and floating values. Uses `PointerIntPair` with low-bit tags.
- `AbstractAttribute` / `AbstractState`: base contracts for all analyses. AAs expose state, `initialize`, `updateImpl`, optional `manifest`, statistics, names, IDs, and state validity/fixpoint behavior.
- State helpers: `BooleanState`, `BitIntegerState`, `IncIntegerState`, `DecIntegerState`, `IntegerRangeState`, `SetState`, `DerefState`, `ValueSimplifyStateType`, `PotentialValuesState`, `DenormalFPMathState`.
- Dependency graph: `AADepGraphNode`, `AADepGraph`, `DepClassTy`. Edges mean the target AA depends on the source AA; changed source schedules target.
- Cache/integration: `InformationCache` stores opcode instruction maps, read/write instructions, retained assume knowledge, must-execute explorer, target library info, CGSCC scope, indirect-callable functions, and uniqued exclusion sets.
- Passes: `AttributorPass`, `AttributorCGSCCPass`, `AttributorLightPass`, `AttributorLightCGSCCPass`, plus `AttributorRunOption`.
- Visible AA interfaces include `AANoUnwind`, `AANoSync`, `AAMustProgress`, `AANonNull`, `AANoRecurse`, `AAWillReturn`, `AAUndefinedBehavior`, `AAIntraFnReachability`, `AANoAlias`, `AANoFree`, `AANoReturn`, `AAIsDead`, `AADereferenceable`, `AAAlign`, `AAInstanceInfo`, `AANoCapture`, `AAValueSimplify`, `AAHeapToStack`, `AAPrivatizablePtr`, `AAMemoryBehavior`, `AAMemoryLocation`, `AAValueConstantRange`, `AAPotentialConstantValues`, `AAPotentialValues`, `AANoUndef`, `AANoFPClass`, `AACallEdges`, `AAExecutionDomain`, `AAInterFnReachability`, `AANonConvergent`, `AAPointerInfo`, `AAAssumptionInfo`, `AAUnderlyingObjects`, `AAInvariantLoadPointer`, `AAAddressSpace`, `AANoAliasAddrSpace`, `AAAllocationInfo`, `AAGlobalValueInfo`, `AAIndirectCallInfo`, and `AADenormalFPMath`.

**Dependencies:** Heavy LLVM IR/analysis/pass infrastructure: attributes, call sites, module/function/value/uses, constant ranges, memory effects, LazyCallGraph/CGSCC, Loop/Dominator/PostDominator analyses, MustExecute, TargetLibraryInfo, OptimizationRemarkEmitter, CallGraphUpdater, DenseMap/SetVector/SmallVector/IntervalMap, debug counters, DOT graph traits, and target triples. Many declarations are `LLVM_ABI`, so this header defines exported API surface used outside the implementation file.

**Integration role:** This is a central IPO analysis/optimization contract. Other Attributor implementations create concrete subclasses for the AA interfaces declared here, register default opportunities through `identifyDefaultAbstractAttributes`, query each other through `getAAFor`, and rely on dependency tracking to converge. Manifestation writes LLVM attributes or records delayed IR edits that `cleanupIR` applies after the analysis phase. The pass structs connect the framework to both module and CGSCC pipelines.

**Risks / sharp edges:**
- State monotonicity is documented as expected but not enforced; bad `updateImpl` implementations can oscillate until the iteration cap forces pessimistic states.
- Dependency correctness matters: using `DepClassTy::NONE` requires explicit `recordDependence`, or updates may be missed.
- `IRPosition` depends on low pointer bits and has several special encodings; misuse of call site argument positions or call-base context can cause wrong lookup/cache behavior.
- `InformationCache` manually destroys allocator-allocated objects; lifetime assumptions are tight.
- Some operations defer IR mutation until manifest/cleanup, so consumers must not assume queued replacements/deletions are immediately reflected in IR.
- Several APIs distinguish `std::nullopt`, `nullptr`, and concrete values for “unknown yet”, “known impossible/unknown”, and “known value”; confusing these would change analysis meaning.
- `PotentialValuesState` invalidates when tracked values reach `MaxPotentialValues`; callers must handle invalid/full-set states before reading the set.
- Pointer/range reasoning uses conservative unknown sentinels and merging; incorrect offset/size modeling can make memory optimizations unsound.
- The chunk ends mid-`AA::hasAssumedIRAttr` macro switch, so later attribute cases and the rest of the file are not visible here.

**Study notes:**
- Start with `IRPosition`, `AbstractState`, and `AbstractAttribute`; most later AA classes are thin interfaces layered on those contracts.
- Track the phase model: `SEEDING -> UPDATE -> MANIFEST -> CLEANUP`. Several methods change behavior depending on phase.
- Learn the query pattern: an AA calls `A.getAAFor<OtherAA>(*this, IRP, DepClass)`, which both returns in-flight information and records dependency unless disabled.
- For adding an AA, the visible file comment gives the checklist: define state + AA, implement pure methods, register default opportunities, add tests/statistics, and register interesting opcodes if repeated IR scans would otherwise be needed.

### Chunk 2: `chunk-5b6cdf0f8bb4-00002-of-00002`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h`

This chunk is the tail of an LLVM Attributor header and shows part of a switch-based helper that maps LLVM IR attribute kinds to Attributor abstract attribute classes and assumed states.

Important visible symbols:

- `CASE(MustProgress, AAMustProgress, );`
- `CASE(NoUndef, AANoUndef, );`
- `CASE(ReadNone, AAMemoryBehavior, AAMemoryBehavior::NO_ACCESSES);`
- `CASE(ReadOnly, AAMemoryBehavior, AAMemoryBehavior::NO_WRITES);`
- `CASE(WriteOnly, AAMemoryBehavior, AAMemoryBehavior::NO_READS);`
- `llvm_unreachable("hasAssumedIRAttr not available for this attribute kind");`

The code uses a `CASE` macro, undefined immediately after use, to reduce repeated switch cases. The visible mappings associate IR attributes with Attributor analyses:

- `ReadNone` maps to `AAMemoryBehavior::NO_ACCESSES`
- `ReadOnly` maps to `AAMemoryBehavior::NO_WRITES`
- `WriteOnly` maps to `AAMemoryBehavior::NO_READS`
- `MustProgress` and `NoUndef` map to their corresponding AA classes without an extra state argument

Dependencies visible here are LLVM’s assertion/unreachable utility via `llvm_unreachable`, plus Attributor abstract attribute types such as `AAMustProgress`, `AANoUndef`, and `AAMemoryBehavior`.

Integration role: this helper appears to support querying whether an assumed IR attribute is available through the Attributor framework. Unsupported attribute kinds intentionally fall into `llvm_unreachable`, meaning callers are expected to restrict inputs to handled attribute kinds.

Risks and study notes:

- Adding a new IR attribute mapping requires updating this switch/macro block consistently.
- The default path is not recoverable; incorrect caller-side filtering could become a debug-time or optimized-build correctness issue.
- Memory behavior attributes are normalized into `AAMemoryBehavior` states, so `readnone`, `readonly`, and `writeonly` are represented by the same abstract attribute class with different assumed behavior.
- This is the end of the header, closing namespace `AA`, namespace `llvm`, and the include guard `LLVM_TRANSFORMS_IPO_ATTRIBUTOR_H`.
