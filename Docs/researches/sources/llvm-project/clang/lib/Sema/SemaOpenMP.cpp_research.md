# Research: sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp/chunk-7c6a6532aef8-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp/chunk-7c6a6532aef8-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp/chunk-7c6a6532aef8-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp/chunk-7c6a6532aef8-00004-of-00005_research.md` |
| 5 | 1048576-1087403 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp/chunk-7c6a6532aef8-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7c6a6532aef8-00001-of-00005`

## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements a large portion of Clang’s semantic analysis support for OpenMP directives, especially data-sharing attributes, capture behavior, OpenMP region setup/teardown, target mapping decisions, and validation for directives/clauses.

**Purpose**

- Maintains OpenMP semantic state during parsing/Sema through `DSAStackTy`, a stack of per-directive data-sharing and mapping metadata.
- Determines whether declarations are `private`, `firstprivate`, `shared`, `threadprivate`, `groupprivate`, `reduction`, mapped, implicitly captured, or captured by reference/value.
- Builds helper AST nodes for OpenMP lowering, including implicit variables, captured expressions, task reduction descriptors, captured region parameters, and canonical loop helper functions.
- Performs diagnostics for invalid OpenMP nesting, duplicate/incompatible clauses, invalid variable use, allocator restrictions, `requires` ordering, and host/device function-call legality.

**Important Symbols And Configuration**

- `DSAStackTy`: central state object for OpenMP Sema. Tracks:
  - `SharingMapTy` entries per nested directive.
  - explicit DSA clauses via `SharingMap`.
  - `Threadprivates`, `Groupprivates`.
  - default data-sharing settings: `DSA_none`, `DSA_shared`, `DSA_private`, `DSA_firstprivate`.
  - OpenMP 5+ `defaultmap` behavior by variable category.
  - loop-control variables, mapped expression components, ordered/nowait/untied/cancel state, task reductions, allocators, declare-target link globals, scan usage, construct traits.
- `DSAVarData`: returned DSA query result containing directive kind, clause kind, modifier, source expression, private copy, implicit location, and pointee-applied flag.
- `getDSA`, `getTopDSA`, `getImplicitDSA`, `hasDSA`, `hasExplicitDSA`: core data-sharing lookup routines.
- `isOpenMPCapturedByRef`: target capture policy implementation, including special handling for scalar/pointer/aggregate variables, `map`, `has_device_addr`, `defaultmap`, reductions, allocator declarations, and runtime `uintptr_t` size/alignment constraints.
- `isOpenMPCapturedDecl`, `isOpenMPPrivateDecl`, `setOpenMPCaptureKind`: bridge DSA decisions into Clang capture machinery.
- `ActOnOpenMPRegionStart` / `ActOnOpenMPRegionEnd`: create and close captured regions, mark implicit references, validate clause combinations, and finalize captures.
- `ActOnOpenMPExecutableDirective`: validates nesting, adds implicit `bind` for `loop`, gathers implicit clauses, and invokes `DSAAttrChecker`.
- `DSAAttrChecker`: AST visitor that discovers implicit firstprivate/private/map requirements and reports DSA violations.
- `CheckOMPThreadPrivateDecl`, `CheckOMPGroupPrivateDecl`, `ActOnOpenMPAllocateDirective`, `CheckOMPRequiresDecl`: directive-specific declaration validation.
- `ActOnOpenMPCanonicalLoop`: wraps `for` / range-for loops into `OMPCanonicalLoop` with generated distance and loop-variable closures.

OpenMP version gates are frequent, using `LangOpts.OpenMP` thresholds such as `<= 31`, `>= 50`, `> 50`, `>= 52`, and `>= 60`. Target/device behavior depends on `OpenMPIsTargetDevice`, `OpenMPUseTLS`, `OpenMPCUDAMode`, `OpenMPOffloadMandatory`, `OpenMPNoNestedParallelism`, and `OpenMPExtensions`.

**Dependencies**

This code is tightly coupled to Clang Sema and AST internals:

- AST nodes: `DeclRefExpr`, `MemberExpr`, `CapturedStmt`, `OMPExecutableDirective`, clause classes, `VarDecl`, `FieldDecl`, `FunctionDecl`, `OMPCapturedExprDecl`.
- Sema services: diagnostics, lookup, typo correction, capture handling, expression building, declaration initialization, captured region APIs.
- OpenMP metadata helpers from `clang/Basic/OpenMPKinds.h` and `llvm::omp`, such as `isOpenMPTargetExecutionDirective`, `getOpenMPCaptureRegions`, directive/clause names, trait properties.
- LLVM containers and utilities: `SmallVector`, `DenseMap`, `SmallDenseMap`, `SetVector`, `PointerEmbeddedInt`, `PointerUnion`, `IndexedMap`.
- AST mutation listeners are notified when variables are marked `threadprivate`, `groupprivate`, or `allocate`.

**Integration Role**

This file sits between parsing and AST/codegen-facing OpenMP representation. It validates OpenMP syntax/semantic rules, annotates declarations, creates implicit clauses/captures, and prepares helper expressions required later by Clang CodeGen/OpenMP lowering.

Notable integration points visible here:

- `SemaOpenMP::InitDataSharingAttributesStack` installs `DSAStackTy` behind `VarDataSharingAttributesStack`.
- Captured regions are created through `SemaRef.ActOnCapturedRegionStart/End`.
- Implicit helper declarations use `buildVarDecl`, `buildDeclRefExpr`, `buildCaptureDecl`, and `buildCapture`.
- OpenMP target capture behavior is encoded into capture attributes such as `OMPCaptureKindAttr`.
- `OMPRequiresDecl`, `OMPThreadPrivateDecl`, `OMPGroupPrivateDecl`, and `OMPAllocateDecl` are created and inserted into the current declaration context.
- `finalizeOpenMPDelayedAnalysis` connects declare-target device typing to delayed host/device diagnostics.

**Risks And Fragile Areas**

- `DSAStackTy` stores many independent OpenMP state flags in one structure; changes to push/pop, ignored stack levels, or current function-scope tracking can affect unrelated directives.
- `isOpenMPCapturedByRef` encodes a dense target-mapping policy table. Pointer/array-section/defaultmap interactions are especially easy to regress.
- Several APIs rely on stack-level arithmetic where levels are outer-to-inner while iterators run inner-to-outer. Off-by-one mistakes would affect captures and DSA lookup.
- Some methods assert strongly on current directive kind or stack state; invalid call ordering could crash in assertion builds.
- `isUsesAllocatorsDecl(unsigned Level, const Decl *D)` ignores its `Level` argument and checks the top stack element in the visible code. That may be intentional or a bug risk.
- `getParentLoopControlVariable` checks `Parent->LCVMap.size() < I`; if `I` is one-based elsewhere, boundary behavior deserves careful review.
- `ActOnOpenMPCanonicalLoop` uses `llvm_unreachable` for unexpected loop shapes; it assumes earlier canonical-loop validation has already normalized input.
- This chunk ends mid-function inside `ActOnOpenMPExecutableDirective`, so implicit clause finalization and later directive creation behavior are not visible.

**Study Notes**

- Start with `DSAStackTy`: it is the conceptual backbone for OpenMP Sema in this file.
- Then trace a directive lifecycle:
  1. `StartOpenMPDSABlock`
  2. `ActOnOpenMPRegionStart`
  3. clause parsing / DSA registration
  4. `ActOnOpenMPRegionEnd`
  5. `ActOnOpenMPExecutableDirective`
  6. `EndOpenMPDSABlock`
- For target offload behavior, focus on `isOpenMPCapturedByRef`, `DSAAttrChecker::VisitDeclRefExpr`, and implicit map generation.
- For diagnostics, study `checkNestingOfRegions`, `checkIfClauses`, `checkReductionClauses`, `checkAllocateClauses`, and `reportOriginalDsa`.
- For loop lowering, `ActOnOpenMPCanonicalLoop`, `buildDistanceFunc`, and `buildLoopVarFunc` show how Sema converts C/C++ loops into OpenMP canonical loop metadata.

### Chunk 2: `chunk-7c6a6532aef8-00002-of-00005`

## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements a large part of Clang semantic analysis for OpenMP executable directives, `declare simd`, `declare variant`, loop canonicalization, and parts of atomic validation. It converts parsed OpenMP clauses and captured statements into typed AST directive nodes while enforcing OpenMP version-specific restrictions.

Important symbols and logic:

- Directive dispatch switch routes `OpenMPDirectiveKind` values to `ActOnOpenMP*Directive` builders, using `ClausesWithImplicit`, `AStmt`, source locations, and loop DSA state.
- Implicit clauses are synthesized for firstprivate/private/map behavior, including `detach`, task reductions, target map defaults, and OpenMP 5.0 default mappers.
- `ActOnOpenMPDeclareSimdDirective` validates `declare simd` use on a single function declaration, checks `simdlen`, `uniform`, `aligned`, `linear`, and linear-step expressions, then attaches `OMPDeclareSimdDeclAttr`.
- `ActOnOpenMPDeclareVariantDirective`, `checkOpenMPDeclareVariantFunction`, and `ActOnOpenMPCall` implement variant matching and call rewriting using `OMPTraitInfo`, `TargetOMPContext`, `VariantMatchInfo`, and `OMPDeclareVariantAttr`.
- `setPrototype` synthesizes prototype parameter declarations for compatible old-style C function declarations.
- `ActOnFinishedFunctionDefinitionInOpenMPAssumeScope` attaches scoped/global `OMPAssumeAttr` to finished functions.
- `OMPDeclareVariantScope` support rewrites variant function names using OpenMP variant mangling and can create implicit base declarations.
- `setBranchProtectedScope` marks captured OpenMP structured blocks as `nothrow` and records branch-protected scope state.
- `LoopIterationSpace`, `OpenMPIterationSpaceChecker`, `ForSubExprChecker`, `LoopCounterRefChecker`, and `checkOpenMPLoop` implement canonical loop recognition, collapse/ordered loop analysis, non-rectangular loop dependency handling, iteration-count construction, counter updates, runtime scheduling helper expressions, and ordered/doacross loop data.
- Loop directive handlers include `ActOnOpenMPSimdDirective`, `ActOnOpenMPForDirective`, `ActOnOpenMPForSimdDirective`, generic `loop` variants, `parallel for`, and `parallel for simd`.
- Structural directive handlers validate and build `sections`, `section`, `dispatch`, `single`, `master`, `masked`, `critical`, `task`, `taskwait`, `taskgroup`, `flush`, `depobj`, `scan`, and `ordered`.
- `OpenMPAtomicUpdateChecker`, `OpenMPAtomicCompareChecker`, and `OpenMPAtomicCompareCaptureChecker` parse and validate allowed `atomic update`, `atomic compare`, and `atomic compare capture` statement forms. The visible `ActOnOpenMPAtomicDirective` begins memory-order and atomic-clause validation.

Dependencies and integration:

- Deeply depends on Clang AST/Sema infrastructure: `Expr`, `Stmt`, `Decl`, `FunctionDecl`, `VarDecl`, `CapturedStmt`, `QualType`, `ASTContext`, `Scope`, diagnostics, implicit conversions, overload resolution, and AST node construction.
- Uses OpenMP semantic state from `DSAStackTy`: current directive, data-sharing attributes, loop-control variables, ordered/doacross clauses, cancel/taskgroup state, target locations, assumptions, and construct traits.
- Produces AST nodes such as `OMPParallelDirective`, `OMPSimdDirective`, `OMPForDirective`, `OMPTaskDirective`, `OMPOrderedDirective`, etc., which downstream CodeGen relies on.
- Helper expressions built in `OMPLoopBasedDirective::HelperExprs` encode lowered loop bounds, iteration variables, preconditions, counters, final values, scheduling variables, and combined-loop bounds for code generation.
- Uses LLVM containers/utilities heavily: `SmallVector`, `DenseMap`, `SmallPtrSet`, `MapVector`, `APSInt`, `StringRef`, `append_range`, and OpenMP trait utilities.

Risks and fragile areas:

- Loop canonicalization is highly stateful. `OpenMPIterationSpaceChecker` relies on strict call ordering: init, condition, increment, then expression synthesis. Incorrect reuse could trip assertions or produce invalid helper expressions.
- Non-rectangular loop support has subtle dependency constraints: it rejects dependency on the current loop counter, multiple inconsistent outer counters, unsupported directives, and record-type/random-access iterator dependencies.
- Iteration-count math deliberately reorganizes expressions and widens/casts types to avoid overflow. Changes here can affect ABI/runtime expectations because OpenMP runtime scheduling expects specific 32-bit or 64-bit integer forms.
- `checkOpenMPLoop` builds many optional helper expressions. Some directive kinds only populate worksharing/runtime fields conditionally, so consumers must tolerate null fields where appropriate.
- `declare variant` call rewriting uses tentative analysis and falls back through applicable variants. Compatibility checks around member functions, appended interop args, templates, and function prototypes are easy to regress.
- Atomic checking relies on AST shape matching and expression profiling to prove repeated `x` references designate the same expression. Overloaded operators, dependent contexts, and compound statements are special cases.
- Several diagnostics are version-gated (`OpenMP >= 50`, `>= 60`, `<= 45`), so behavior depends strongly on `LangOpts.OpenMP`.

Study notes:

- Read this chunk as three major subsystems: directive dispatch/building, OpenMP loop lowering, and atomic/variant validation.
- For loop directives, follow the path: `ActOnOpenMP*LoopDirective` -> `checkOpenMPLoop` -> `checkOpenMPIterationSpace` -> `OpenMPIterationSpaceChecker`.
- For `declare variant`, follow declaration-time validation through `checkOpenMPDeclareVariantFunction` and runtime call specialization through `ActOnOpenMPCall`.
- For structured-block directives, most handlers first validate clause combinations or statement shape, then mark branch-protected scope, then create the corresponding `OMP*Directive` AST node.
- For atomics, the visible implementation is mostly recognizer code: it maps source statement forms into semantic pieces like `X`, `V`, `E`, `D`, condition expressions, and update expressions for later directive construction.

### Chunk 3: `chunk-7c6a6532aef8-00003-of-00005`

## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements Clang semantic actions for many OpenMP executable directives and clauses. It validates directive bodies/clauses, emits diagnostics, builds helper AST for OpenMP loop transformations, and creates final `OMP*Directive` / `OMP*Clause` AST nodes.

Important directive handlers include `ActOnOpenMPAtomicDirective` tail logic for `read`, `write`, `update`, `capture`, and `compare`; target-family actions such as `ActOnOpenMPTargetDirective`, `ActOnOpenMPTargetDataDirective`, `ActOnOpenMPTargetTeams*`; taskloop/distribute/teams variants; and transformation directives `tile`, `stripe`, `unroll`, `reverse`, `split`, `interchange`, and `fuse`.

Key helpers/configuration:
- `hasClauses`, `isClauseMappable`, `checkNumExprsInClause`, `checkReductionClauseWithNogroup` enforce directive-level restrictions.
- `checkTransformableLoopNest`, `checkTransformableLoopSequence`, `analyzeLoopSequence`, `NestedLoopCounterVisitor`, `updatePreInits`, `addLoopPreInits`, `collectLoopStmts`, `makeFloorIVRef` support OpenMP 6.0 loop transformation analysis and AST rewriting.
- `getOpenMPCaptureRegionForClause` maps clause expression evaluation to the correct OpenMP capture region for combined directives.
- `PerformOpenMPImplicitIntegerConversion`, `isNonNegativeIntegerValue`, and `VerifyPositiveIntegerConstantInClause` centralize integer/constant validation.
- Clause builders dispatch through `ActOnOpenMPSingleExprClause`, `ActOnOpenMPSimpleClause`, `ActOnOpenMPSingleExprWithArgClause`, `ActOnOpenMPVarListClause`, and specialized methods for `if`, `final`, `num_threads`, `sizes`, `counts`, `permutation`, `default`, `schedule`, `interop`, etc.

Dependencies are Clang AST/Sema infrastructure: `Stmt`, `Expr`, `ForStmt`, `CXXForRangeStmt`, `CompoundStmt`, `DeclStmt`, `VarDecl`, `CapturedStmt`, `OMPClause`, `OMPExecutableDirective`, `OMPLoopBasedDirective::HelperExprs`, `DSAStack`, `ASTContext`, `Scope`, diagnostics in `diag::*`, and LLVM utilities such as `SmallVector`, `ArrayRef`, `BitVector`, `APSInt`, `FoldingSetNodeID`, `Twine`, and range helpers.

Integration role: this is the semantic bridge between parsed OpenMP syntax and Clang’s OpenMP AST. It rejects invalid OpenMP constructs early, records data-sharing/capture state in `DSAStack`, builds normalized loop helper expressions through `checkOpenMPLoop`, and sometimes constructs transformed ASTs that later codegen or nested directives can consume.

Major risks and complexity:
- Loop transformation code must avoid AST node reuse; many lambdas clone expressions via `CaptureVars` for this reason.
- Dependent template contexts are handled by delaying transformations and returning directives with null transformed statements/preinits; later instantiation must revisit validity.
- Transformation directives manually synthesize loops, induction variables, preinits, conditional expressions, and counter updates. Bugs here can change iteration counts, ordering, or range-for semantics.
- `fuse`, `split`, and `looprange` handling is especially stateful: it tracks selected loop ranges, helper variables, transformation preinits, and generated top-level loop counts.
- Clause capture-region selection is subtle for combined directives; wrong capture placement can affect evaluation timing and codegen.
- Several OpenMP-version gates are visible, especially OpenMP 5.0/5.1/5.2/6.0 behavior, plus extension clauses like `ompx_bare`.

Study notes:
- Start with `checkOpenMPLoop` call sites: most loop directives validate canonical loops, fill `HelperExprs`, then optionally call `finishLinearClauses` and SIMD clause checks.
- For transformation directives, compare the comments showing generated loop shapes with the constructed `ForStmt`/`CompoundStmt` nodes.
- For clause semantics, follow the dispatch methods first, then specialized builders.
- Diagnostics are intentionally paired with source ranges and notes; preserving precise locations is part of the semantic contract.

### Chunk 4: `chunk-7c6a6532aef8-00004-of-00005`

## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements a large part of Clang semantic analysis for OpenMP clauses and declarations. It validates clause syntax/semantics, diagnoses OpenMP-version-specific restrictions, records data-sharing attributes in `DSAStack`, and builds AST clause nodes plus helper expressions used later by CodeGen.

Purpose and major areas:
- Data-sharing clauses: `private`, `firstprivate`, `lastprivate`, `shared`, `linear`, `copyin`, `copyprivate`, `allocate`, `nontemporal`, `inclusive`, `exclusive`.
- Reduction support: built-in reductions, user-defined `declare reduction`, `task_reduction`, `in_reduction`, `inscan`, OpenMP 6.0 private-variable reductions, array-section reductions, taskgroup reduction metadata.
- Target/data-mapping support: `map`, `to`, `from`, `use_device_ptr`, `use_device_addr`, `is_device_ptr`, `has_device_addr`, `defaultmap`, `device`, declare-target handling.
- OpenMP declarative constructs: `declare reduction`, `declare mapper`, `declare target`.
- Dependence/task clauses: `depend`, `depobj`, `detach`, `priority`, `grainsize`, `num_tasks`, `num_teams`, `thread_limit`, `dist_schedule`, `hint`.

Important symbols and helpers:
- `ActOnOpenMP*Clause` methods are parser-facing semantic builders returning `OMPClause *`.
- `DSAStack` is central state: tracks current directive, data-sharing attributes, mappable expression components, taskgroup reductions, defaultmap settings, iterator variables, required OpenMP typedefs.
- `getPrivateItem`, `buildVarDecl`, `buildDeclRefExpr`, `buildCapture`, `buildPreInits`, `buildPostUpdate` are recurring local helpers used to normalize list items and create pseudo/private variables.
- `ReductionData` accumulates parallel arrays needed to create reduction-family clause ASTs.
- `actOnOMPReductionKindClause` is the shared reduction implementation for `reduction`, `task_reduction`, and `in_reduction`.
- `MapBaseChecker` walks map-like expressions and records `OMPClauseMappableExprCommon` components while enforcing lvalue, member, array-section, pointer, and contiguity rules.
- `MappableVarListInfo` carries processed expressions, base declarations, components, and mapper refs for map/motion clauses.
- `buildDeclareReductionRef`, `buildUserDefinedMapperRef`, `argumentDependentLookup`, and `filterLookupForUDReductionAndMapper` implement reduction/mapper name resolution, including C++ ADL and dependent-context deferral.
- `findOMPDependT`, `findOMPEventHandleT`, and visible `findOMPAlloctraitT` locate OpenMP runtime typedefs by name and cache them in `DSAStack`.

Configuration/version behavior:
- Many checks branch on `getLangOpts().OpenMP`: notable gates include OpenMP 4.5 map/data-sharing conflicts, 5.0 mapper/depend/defaultmap behavior, 5.1 motion/depend modifiers, 5.2 device constants and map defaults, and OpenMP 6.0 reduction/private/defaultmap changes.
- `getLangOpts().OpenMPIsTargetDevice`, `OpenMPSimd`, `CPlusPlus`, and `HIP` affect diagnostics and lowering assumptions.
- Target/device behavior depends on current directive classification helpers such as `isOpenMPTargetExecutionDirective`, `isOpenMPWorksharingDirective`, `isOpenMPSimdDirective`, `isOpenMPTaskingDirective`.

Dependencies and integration:
- Depends heavily on Clang Sema, AST, diagnostics, lookup, type system, expression building, and OpenMP AST clause classes.
- Produces AST nodes such as `OMPFirstprivateClause`, `OMPLastprivateClause`, `OMPReductionClause`, `OMPMapClause`, `OMPDeclareReductionDecl`, and `OMPDeclareMapperDecl`.
- Helper pseudo variables like `.reduction.lhs`, `.lastprivate.src`, `.copyin.dst`, `.linear.step`, and private copies encode semantic operations for later CodeGen.
- Mappable expression component lists are stored in `DSAStack` so later clauses can detect storage overlap and clause conflicts.
- Declare-target attributes are attached to `VarDecl`, `FunctionDecl`, and `FunctionTemplateDecl`, with mutation listener notification.

Risks and edge cases:
- Many routines maintain parallel vectors; missing pushes on error paths can desynchronize clause construction if edited carelessly.
- Dependent contexts deliberately defer analysis using null placeholders or unresolved lookup expressions; eager diagnostics here could break templates.
- Array sections are complex: contiguity, whole-size vs unity-size checks, pointer bases, VLA fallback, and OpenMP-version differences are all intertwined.
- Map conflict logic is subtle because same-construct conflicts and enclosing data-environment conflicts use different rules.
- `hasUserDefinedMapper` appears to have an easily misread ambiguity check: `bool IsAmbiguous = !Paths.isAmbiguous(...)`; changes here require tests.
- Several diagnostics depend on exact directive kind and OpenMP version, so broad refactors risk regressions across old standards.
- Implicit mapper generation mutates declaration contexts and scope chains; incorrect ownership/context setup could affect lookup or serialization.
- Declare-target handling warns/errors for use-after-marking, HIP mode, `local`/`device_type` combinations, threadprivate variables, and global initializer propagation.

Study notes:
- Start with `actOnOMPReductionKindClause` for reduction semantics; it shows the general pattern: validate item, resolve operation, build pseudo variables, register DSA, then create clause data.
- Study `MapBaseChecker` with examples of `s.x`, `s.arr[0]`, `p[:n]`, `this->field`, and pointer arithmetic; this class encodes most map-expression legality.
- For target mapping, read `checkMappableExpressionList` together with `checkMapConflicts`; they form the core validation pipeline for `map`, `to`, and `from`.
- For declaration directives, compare `ActOnOpenMPDeclareReductionDirectiveStart/End` with `ActOnOpenMPDeclareMapperDirective`; both implement same-scope redeclaration checks and chained previous declarations.
- Keep CodeGen coupling in mind: many “fake” declarations and expressions exist specifically so later lowering can synthesize copies, assignments, reductions, captures, and mapper calls.

### Chunk 5: `chunk-7c6a6532aef8-00005-of-00005`

## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk is the semantic-analysis layer for a broad set of OpenMP clauses and OpenMP-specific expression forms. It validates parsed inputs, emits diagnostics, records side effects in the OpenMP data-sharing stack, and constructs the corresponding Clang AST nodes such as `OMPUsesAllocatorsClause`, `OMPAffinityClause`, `OMPDoacrossClause`, `ArraySectionExpr`, `OMPArrayShapingExpr`, and `OMPIteratorExpr`.

Important symbols and behavior:
- `ActOnOpenMPUsesAllocatorClause(...)` enforces OpenMP allocator rules:
  - Requires `omp_allocator_handle_t` via `findOMPAllocatorHandleT(...)`.
  - Requires `omp_alloctrait_t` when traits are present via `findOMPAlloctraitT(...)`.
  - Distinguishes predefined allocators from user-defined ones with `getAllocatorKind(...)` and `OMPAllocateDeclAttr::AllocatorTypeTy`.
  - Requires non-predefined allocators to be non-const lvalues when traits are specified, rejects predefined allocators with traits, and records accepted decls in `DSAStack->addUsesAllocatorsDecl(...)`.
- `ActOnOpenMPAffinityClause(...)` normalizes locator expressions to addressable lvalues / array items, using tentative unary `&` formation to test addressability.
- `ActOnOpenMPBindClause(...)`, `ActOnOpenMPXAttributeClause(...)`, `ActOnOpenMPXBareClause(...)`, `ActOnOpenMPHoldsClause(...)`, `ActOnOpenMPDirectivePresenceClause(...)`, and `ActOnOpenMPNullaryAssumptionClause(...)` are mostly thin AST constructors with enum validation where needed.
- `ActOnOpenMPXDynCGroupMemClause(...)` and `ActOnOpenMPDynGroupprivateClause(...)` validate integer expressions, optionally capture them for enclosing OpenMP regions with `tryBuildCapture(...)` and `buildPreInits(...)`, and attach helper pre-init statements.
- `ActOnOpenMPDoacrossClause(...)` validates allowed `source`/`sink` modifiers for `ordered`, delegates common dependence parsing to `ProcessOpenMPDoacrossClauseCommon(...)`, and registers the dependency with the parent ordered region.
- `ActOnOMPArraySectionExpr(...)` implements OpenMP array-section semantics:
  - Handles placeholder expressions and dependent forms.
  - Requires pointer/array bases, integral lower/length/stride, complete non-function element type, non-negative length, positive stride, and OpenMP-version-sensitive length rules.
  - Produces `ArraySectionExpr` with either dependent or `Context.ArraySectionTy` type.
- `ActOnOMPArrayShapingExpr(...)` requires a pointer base to complete pointee type and positive integral dimensions, then constructs `OMPArrayShapingExpr`.
- `ActOnOMPIteratorExpr(...)` builds iterator variable declarations, checks type restrictions (integral or pointer, non-const), converts begin/end, validates nonzero integral step, and synthesizes helper expressions for loop cardinality and iterator-update logic in non-dependent contexts.
- `checkOMPAssumeAttr(...)` and `handleOMPAssumeAttr(...)` validate `omp::assume` strings against `llvm::getKnownAssumptionStrings()` and emit typo suggestions via edit distance.

Dependencies and integration role:
- Core dependencies are `ASTContext`, `SemaRef`, Clang AST node factories/constructors, diagnostics (`diag::...`), OpenMP clause enums, and the OpenMP data-sharing stack `DSAStack`.
- This code sits between parser output and finalized AST. Its decisions affect later code generation by determining which OpenMP clauses/expressions are legal, how they are represented, and which declarations/expressions are captured or tracked for mapping/allocation behavior.

Risks and edge observations visible in this chunk:
- `ActOnOpenMPUsesAllocatorClause(...)` continues after per-entry errors and still creates a clause from surviving entries; downstream code must tolerate partially dropped inputs.
- Both `ompx_dyn_cgroup_mem` and `dyn_groupprivate` comments say “positive integer,” but the visible call is `isNonNegativeIntegerValue(..., StrictlyPositive=false)`, so this chunk appears to allow zero unless that helper enforces stricter rules indirectly.
- Iterator helper math is synthesized from generic builtin ops; there is no explicit overflow handling in this chunk, so behavior relies on normal Clang expression semantics.
- Some diagnostics are reused for multiple failure modes, e.g. const-qualified iterator types report through `err_omp_iterator_not_integral_or_pointer`, which may obscure the precise reason.

Study notes:
- To follow the full dataflow, the next useful files are the AST clause/expression definitions and the `DSAStack` implementation referenced here.
- Diagnostics matter heavily in this area; matching `diag::err_omp_*` IDs to their definitions will clarify intended user-facing semantics.
- The OpenMP version gates in this chunk (`getLangOpts().OpenMP < 52`, `< 60`) are worth tracking because behavior changes are encoded directly in Sema rather than isolated in a policy layer.
