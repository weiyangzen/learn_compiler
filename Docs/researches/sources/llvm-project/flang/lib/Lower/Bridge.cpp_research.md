# Research: sources/llvm-project/flang/lib/Lower/Bridge.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_066884040e65_0001: lines 1-5921
- chunk_9b17e31d4293_0002: lines 5922-7167

## Synthesized Findings

### chunk_066884040e65_0001 lines 1-5921

# Chunk Research: chunk_066884040e65_0001

Source path: `sources/llvm-project/flang/lib/Lower/Bridge.cpp`
Line range: 1-5921

## Scope

This chunk contains the front part of Flang's lowering bridge from the pre-FIR tree to FIR/HLFIR/MLIR. It includes file-level includes and options, helper data structures for loops and construct cleanup, component/type-info emission helpers, most of the `FirConverter` class, and many `genFIR` overloads for executable Fortran constructs. The chunk ends in the middle of `FirConverter::genFIR(const Fortran::parser::ReturnStmt &)`, so return lowering is only partially visible here.

## APIs And Entry Points

- `forceLoopToExecuteOnce` is a static command-line option that can force unstructured loop trip counts to be at least one.
- `IncrementLoopInfo` records all control data needed to lower structured and unstructured increment loops: loop variable symbol/value, bounds/step/mask expressions, locality and reduction lists, loop operation, trip/step temporaries, and basic blocks for unstructured loop regions.
- `ConstructContext` tracks an active construct evaluation, its statement cleanup context, an optional selector entity for SELECT RANK, and whether a local symbol scope was pushed.
- `gatherComponentNonDefaultLowerBounds` and `gatherComponentInit` collect derived-type component metadata for `fir.dt_component`, including constant non-default lower bounds and default component initializer globals or procedure pointer targets.
- `emitUseStmtOp`, `emitModuleDebugImports`, and `emitUseStatementsFromFunit` preserve frontend USE-statement metadata as FIR debug import operations when the lowering option is enabled.
- `TypeInfoConverter` is a private helper that registers derived type RTTI work and later emits runtime type-info globals plus `fir.type_info` operations, dispatch table entries, and component metadata.
- `FirConverter` implements `Fortran::lower::AbstractConverter`. Its public `run(pft::Program &)` is the main chunk-visible translation entry: lower common blocks, declare functions, lower module declarations, materialize imported OpenMP mappers, define intrinsic module constants, lower all program units, create derived-type RTTI, generate `main` if needed, then finalize OpenMP lowering.
- `FirConverter::declareFunction` creates all function declarations, computes host-associated symbols required by internal procedures, and recursively declares contained procedures.
- Abstract-converter overrides expose symbol lookup/binding, expression lowering (`genExprAddr`, `genExprValue`, `genExprBox`), type translation, current location/scope/module/builder access, name mangling, STAT/ERRMSG lowering, host association tuple and dummy argument state, coarray feature checks, derived-type-info registration, unique literal naming, mutable box generation, and HLFIR/FIR assignment helpers.
- `genFIR` overloads in this range lower CALL, computed/assigned/arithmetic GOTO, DO, IF, CASE, FORALL, WHERE, OpenACC/OpenMP, CUF kernel DO, SELECT CASE/RANK/TYPE, ASSOCIATE, BLOCK, CHANGE TEAM, IO, allocation/deallocation, NULLIFY, coarray/event/team/lock statements, assignments, ASSIGN labels, FORMAT, PAUSE, FAIL IMAGE, STOP, and the beginning of RETURN.

## Control Flow

`FirConverter::run` performs staged lowering. It first emits global/common/function declaration state outside function operations so declarations and module-scope objects are available before bodies. It then lowers each top-level PFT unit through `lowerFunc`/`lowerMod`, postpones derived-type RTTI until all possible function targets exist, and finally emits runtime `main` plus OpenMP finalization.

Function declaration flow uses `CalleeInterface` for every entry point, resets the active entry, scans contained functions for host-associated escapees, stores those escapees on the PFT function unit, then declares internal procedures recursively. Host association discovery follows ultimate symbols, recognizes objects, procedure pointers, dummies, and namelists, expands namelists to their member objects, and only captures symbols from enclosing main/subprogram scopes.

Symbol lookup prefers HLFIR variable definitions and translates them back to extended values, but falls back for function results, procedures, common blocks, and OpenMP privatized intrinsic values. Binding uses `genDeclareSymbol`, shallow/one-level lookup for scopes, and forced rebinding for loop controls, associating entities, and CUDA implicit transfer remapping.

Branch generation distinguishes direct MLIR branch emission from OpenACC region exits. If a branch exits the current OpenACC region, it stores a selector id, records the external target, and branches through OpenACC exit handling. Construct exit branches walk the active construct stack from innermost outward and finalize statement contexts for every scope being exited.

Multiway branches are shared by computed GOTO, assigned GOTO, alternate return calls, arithmetic IF, and IO condition branches. For plain integer selections without exit cleanup, `fir::SelectOp` is emitted. Otherwise the converter creates explicit comparison/branch sequences so cleanup blocks can be inserted before reaching targets. Arithmetic IF uses comparisons against zero; IO treats END/EOR as negative status values and ERR as any remaining positive/nonzero error case.

DO lowering chooses among unstructured infinite/while loops, structured `scf.while` for a restricted DO WHILE subset, structured `fir.do_loop`, structured `fir.do_concurrent.loop`, unstructured increment loop blocks, OpenACC loop lowering, and collapsed OpenACC loop body-only lowering. Increment loop begin/end helpers evaluate bounds and steps, set integer overflow flags when wraparound is disabled, allocate trip/step temporaries for unstructured loops, emit masks and locality handling, and attach loop annotations/access groups from compiler directives.

IF lowering uses structured nested `fir.if` when PFT analysis allows it. Otherwise it collects final evaluations in the construct, emits conditional branches among PFT blocks, and uses construct-exit cleanup for evaluations that leave the construct.

CASE and SELECT RANK constructs use `genCaseOrRankConstruct` to push construct context, lower nested evaluations, and add missing fallthrough/exit branches. SELECT CASE lowers selectors as character, logical, integer, or unsigned integer and chooses either `fir.select_case` or explicit comparisons for logical/character/unstructured cases.

SELECT RANK creates a selector HLFIR entity, handles assumed-size selectors by branching to `RANK(*)` or default before rank dispatch, emits `fir.select_case` on `fir.box_rank`, and maps each rank case associating entity by converting the selector box to a case-specific ranked type.

SELECT TYPE builds a `fir.select_type` from type guard blocks and exact/subclass type attributes, preserves the original default guard position for subsequent case processing, then maps each type guard associating entity to an appropriately narrowed pointer/box/character entity in the guard block.

FORALL lowering has two paths in this chunk. Older explicit iteration-space lowering creates unordered `fir.do_loop` nests and masks with `fir.if`. HLFIR FORALL lowering creates nested `hlfir.forall`, `hlfir.forall_index`, and optional `hlfir.forall_mask` regions, mapping control variables through HLFIR variable definitions.

WHERE lowering creates `hlfir.where` and `hlfir.elsewhere` operations with mask/body regions. WHERE statements are lowered by wrapping a single assignment in an HLFIR where region. Array and pointer assignments inside WHERE/FORALL use `hlfir.region_assign`.

OpenACC lowering pushes local symbol scopes except for cache constructs, creates selector-based jump tables for unstructured exits, delegates operation generation to `genOpenACCConstruct`, handles collapse/force sinking of prologue and epilogue statements, lowers nested body evaluations, emits post-region jump tables, and branches to the function final block when an ACC loop exit condition indicates early return.

OpenMP lowering delegates executable and declarative constructs to OpenMP lowering helpers, tracks whether target/device code is present, gathers deferred declare-target work, and restores the original builder insertion point.

Assignment lowering classifies intrinsic, user-defined, pointer, allocatable, CUDA transfer, vector-subscripted, WHERE/FORALL, and ordinary scalar/array assignments. It evaluates RHS/LHS in the right context, inserts implicit type/kind conversions, selects direct `hlfir.assign`, CUF data transfer ops, allocatable array assignment helpers, array-of-pointer assignment helpers, or `hlfir.region_assign` with separate RHS/LHS/user-defined-assignment regions.

## State And Data Structures

- `FirConverter` owns references to the lowering bridge and derived state: folding context, MLIR symbol table, local symbol map, state stack, type construction stack, type info converter, expression value override pointer, literal expression/name storage, host association tuple value, dummy argument scope, registered dummy symbols/positions, current function unit, active construct stack, OpenACC region exit stack, OpenMP device/deferred-declare-target state, loop/block id maps, implicit and explicit iteration spaces, and CUDA/OpenACC/OpenMP-related context through the bridge.
- `localSymbols` is the dominant mutable state for lexical scopes and symbol-to-IR mappings. The chunk frequently pushes and pops scopes for ASSOCIATE, BLOCK, DO CONCURRENT locality, FORALL, OpenACC constructs, SELECT RANK/TYPE case mappings, and CUDA implicit transfer remapping.
- `StatementContext` objects defer cleanup/finalization for temporaries and construct exits. Procedure-level `bridge.fctCtx()`, OpenACC context, and construct-local contexts are finalized at returns, branches, block exits, and region yields.
- `scopeBlockIdMap` and `blockId` distinguish mangled names for BLOCK scopes. BLOCK lowering also emits stack save/restore cleanup and instantiates block variables.
- `activeConstructStack` is used for cleanup-aware exits and selector state for SELECT RANK. A pushed construct marks the PFT evaluation active and may own a symbol-map scope.
- `IncrementLoopInfo` carries both structured loop operations and unstructured block/temporary state, allowing one code path to generate begin/end code for nested increment loops.
- `TypeInfoConverter` maintains two registration vectors and a `seen` set. The two-vector stack prevents recursive type-info generation from invalidating or infinitely recursing through newly discovered derived types.
- `literalNamesMap`, `literalExprsStorage`, and `uniqueLitId` provide stable generated global names for constant expressions while checking for global name collisions and prefix conflicts.
- OpenACC unstructured exits use `AccRegionExitInfo` entries with a selector temporary, incrementing ids, and recorded target blocks.
- CUDA assignment helpers temporarily remap device-resident RHS symbols to host temporaries in `localSymbols` and later free those temporaries after assignment.

## Dependencies

This chunk is tightly integrated with Flang lowering, optimizer, parser, semantics, runtime, and MLIR:

- Lowering APIs: `Allocatable`, `CUDA`, `CallInterface`, `ConvertCall`, `ConvertExpr`, `ConvertExprToHLFIR`, `ConvertType`, `ConvertVariable`, `DirectivesCommon`, `HostAssociations`, `IO`, `IterationSpace`, `Mangler`, `MultiImageFortran`, `OpenACC`, `OpenMP`, `PFTBuilder`, `Runtime`, `StatementContext`, reduction processing, and lowering utilities.
- FIR/HLFIR builders and dialects: `fir::FirOpBuilder`, `fir::DoLoopOp`, `fir::DoConcurrentLoopOp`, `fir::SelectOp`, `fir::SelectCaseOp`, `fir::SelectTypeOp`, `fir::TypeInfoOp`, `fir::DTEntryOp`, `fir::DTComponentOp`, `hlfir::Entity`, `hlfir::AssignOp`, `hlfir::RegionAssignOp`, `hlfir::ForallOp`, `hlfir::WhereOp`, and related helpers.
- Runtime builder APIs: assign, character, derived initialization, exceptions, main, ragged, stop, allocation/deallocation, IO, coarray/multi-image operations, and CUDA data transfer/synchronization.
- Semantic/parser dependencies: PFT evaluations and units, parse-tree statement classes, preserved USE statements, labels, scopes, symbols, dynamic type, expression analysis, host association details, object/procedure/entity details, OpenMP data-sharing attributes, and runtime type-info helpers.
- MLIR dependencies: SCF while, CF branches, arithmetic comparisons, symbol tables, locations/fused locations, state stack, regions/blocks, operation walking, and LLVM loop annotation/access-group attributes.
- LLVM utilities: command-line option, debug logging, `ScopeExit`, small vectors/sets, string sets, error handling, filesystem/path utilities, and target machine support.

## Risks And Edge Cases

- Many paths assume semantic analysis and PFT branch analysis are correct and enforce this with `assert`, `CHECK`, `DEREF`, or fatal errors. Invalid PFT block layout, missing labels, missing selector symbols, or unmapped symbols can crash or emit fatal diagnostics.
- The chunk mixes structured and unstructured lowering. Incorrect `lowerAsStructured`, `lowerAsUnstructured`, `forceAsUnstructured`, or block predecessor/successor metadata can produce malformed regions, missing terminators, or cleanup code skipped on exits.
- Construct cleanup is subtle: early branches finalize every exited construct's `StatementContext`, while normal construct lowering pushes/pops scopes separately. Any missed `popScope`, insertion-point restore, or cleanup finalization may leak symbols, restore the stack at the wrong point, or create invalid IR.
- Host-associated cloning has TODO gaps for polymorphic host-associated copies and derived type length parameters in `fir::BoxValue`. Allocatable/pointer descriptor initialization is complex and sensitive to OpenMP/DO CONCURRENT locality semantics.
- Type info generation intentionally delays RTTI until after function declarations. Recursive type registration is handled by alternating vectors, but changes to type conversion/global emission could reintroduce ordering or infinite recursion hazards.
- Loop lowering uses integer no-signed-wrap flags unless wraparound is requested. Incorrect application to non-integer or semantically wrapping cases would affect optimization legality. Real-control unstructured loops compute trip count using floating arithmetic and conversion to index.
- `forceLoopToExecuteOnce` changes loop semantics for testing/debugging and is a global option that affects unstructured loop trip counts.
- SELECT CASE has separate behavior for character/logical/integer selectors, including a special logical default skip. Unsigned integer selectors are converted to signless select types, so interval interpretation depends on prior semantic constraints.
- SELECT TYPE has intricate bookkeeping for CLASS DEFAULT position. `typeGuardIdx` indexes both attribute/block vectors and `typeCaseScopes`; mismatch could bind associating entities to the wrong narrowed type.
- SELECT RANK handles assumed-size before `fir.select_case`; allocatable/pointer selectors skip the assumed-size check. Character mutable boxes need non-deferred length parameter repair.
- OpenACC forced collapse code manually sinks prologue/epilogue evaluations and tracks skipped nodes. This is sensitive to nested PFT shape and may double-lower or omit statements if the PFT differs from expected DO nesting.
- OpenACC unstructured exit selectors and jump-table generation assume branches exiting nested regions can be represented by integer selector stores. Interactions with construct cleanup and final blocks are high-risk.
- CUF kernel lowering has TODO for DO CONCURRENT locality specs and expects specific nested loop PFT shapes. It manually binds induction variables and emits `cuf::KernelOp` regions.
- Assignment lowering contains several special cases: whole allocatable reallocation, polymorphic allocatable assignment, user-defined assignment to pointer/allocatable dummies, vector-subscript LHS, CUDA host/device transfers, implicit transfer temporaries, and HLFIR region assignment cleanup. These paths are prone to insertion-point, cleanup, and aliasing bugs.
- Pointer assignment inside FORALL cannot always handle non-deferred type parameters unless they are constants cloneable into the region; otherwise it reaches TODO.
- Coarray critical constructs are explicit TODOs in this chunk, while other coarray/team/event/lock operations delegate to multi-image helpers.
- The chunk ends before `ReturnStmt` lowering is complete. Visible code finalizes active construct contexts, handles main-program returns, and begins alternate return handling, but the actual alternate return store and final branch behavior are outside the assigned range.

## Unresolved Cross-Chunk References

- `lowerCommonBlocks`, `lowerModuleDeclScope`, `createIntrinsicModuleDefinitions`, `lowerFunc`, `lowerMod`, `finalizeOpenMPLowering`, `instantiateVar`, `startBlock`, `maybeStartBlock`, `blockIsUnterminated`, `getEval`, `setCurrentPosition`, `setCurrentPositionAt`, and many other `FirConverter` methods are referenced but not defined in lines 1-5921 or continue after this chunk.
- `ReturnStmt` lowering starts at line 5904 and continues past line 5921. Later chunk(s) must document alternate return assignment, final-block creation, OpenACC early-return handling, and normal branch-to-final-block logic.
- NOP `genFIR` overloads, the generic `genFIR(pft::Evaluation &)`, function/body lowering helpers, and class member declarations after the current visible methods likely appear after line 5921 and are needed to understand dispatch over all parse-tree variants.
- OpenACC/OpenMP/CUDA/coarray/IO/allocatable helper implementations are delegated to other files included at the top of the chunk. This report only captures how Bridge.cpp invokes and sequences them.
- Derived-type RTTI depends on `createRuntimeTypeInfoGlobal`, `translateDerivedTypeToFIRType`, runtime type-info symbol generation, and FIR type-info operation builder behavior outside this chunk.
- HLFIR array assignment, WHERE/FORALL region implementation, vector-subscript elemental address conversion, and user-defined assignment conversion are delegated to lower-level helpers outside this chunk.
- The final per-file behavior of `Bridge.cpp` requires later chunks for procedure entry/body lowering, evaluation dispatch, member data declarations, public `LoweringBridge` APIs, and any file-level functions after `FirConverter`.


### chunk_9b17e31d4293_0002 lines 5922-7167

# Chunk Research: chunk_9b17e31d4293_0002

Source: `sources/llvm-project/flang/lib/Lower/Bridge.cpp`
Line range: 5922-7167

## Scope

This chunk covers the tail of `FirConverter`, including return and branch handling for simple control-transfer statements, evaluation dispatch, function entry and exit setup, module/global lowering helpers, explicit/implicit iteration-space analysis for `FORALL`/`WHERE`, constant-expression name mangling, deferred OpenMP finalization, converter state fields, and the public `LoweringBridge` constructor/destructor plus a cleanup helper.

## APIs and Responsibilities

- `genFIR(const parser::*Stmt&)` overloads at lines 5949-5986 handle `CYCLE`, `EXIT`, and `GOTO` by branching to the current evaluation's `controlSuccessor`, while many structural/end statements are no-ops because surrounding construct lowering or generic block management emits the necessary IR.
- `genFIR(pft::Evaluation&, bool)` at lines 5988-6018 is the per-evaluation dispatcher. It may start the evaluation block, creates a scoped symbol-map frame for constructs inside an OpenACC loop, updates `evalPtr` and source position, then visits the evaluation statement variant.
- `mapDummiesAndResults()` at lines 6020-6078 maps MLIR function entry block arguments to Fortran dummy/result symbols through `mapBlockArgToDummyOrResult()`. It tracks 1-based source dummy positions for debug info, handles character address+length lowering with `CharacterExprHelper::createEmboxChar()`, creates a `fir.dummy_scope` unconditionally, and maps hidden result arguments when present.
- `instantiateVar()` at lines 6080-6087 delegates variable instantiation to `Fortran::lower::instantiateVariable()` and then attaches OpenMP symbol properties for symbols.
- `manageFPEnvironment()` at lines 6089-6157 emits runtime/libm calls and function cleanup callbacks to preserve IEEE exception flags, halting mode, rounding mode, and target-supported underflow mode across procedure calls.
- `startNewFunction()` at lines 6159-6351 creates the function builder and entry setup, maps arguments, handles host association and result variables, creates local blocks, initializes alternate-return state, and optionally branches into alternate-entry lowering.
- `createEmptyBlocks()`, `blockIsUnterminated()`, `startBlock()`, and `maybeStartBlock()` at lines 6353-6409 provide block pre-creation and insertion-point management for the unstructured/structured PFT lowering model.
- `eraseDeadCodeAndBlocks()` and `endNewFunction()` at lines 6411-6446 terminate the lowered procedure, remove unreachable blocks and region dead code, delete the builder, and reset converter state.
- `createBuilderOutsideOfFuncOpAndDo()` at lines 6448-6478 creates a temporary "Sham" function solely to satisfy `FirOpBuilder` assumptions while emitting globals outside a real procedure.
- `lowerBlockData()`, `lowerCommonBlocks()`, `createIntrinsicModuleDefinitions()`, `lowerFunc()`, `lowerModuleDeclScope()`, and `lowerMod()` at lines 6480-6608 drive non-statement lowering for block data, common blocks, intrinsic module constants, functions, module declarations, and contained module procedures.
- Source-location and current-evaluation helpers at lines 6610-6645 maintain `currentPosition`, `evalPtr`, and expression-shape queries.
- `analyzeExplicitSpace()` overloads and `addMaskVariable()` at lines 6651-6850 analyze nested `FORALL`/`WHERE` iteration and mask expressions, register control variables and LHS/RHS expression use, allocate ragged-array headers for `WHERE` masks, and attach cleanup deallocation.
- `getConstantExprManglePrefix()` at lines 6854-6895 returns mangling prefixes for constant array literals, with derived constants using the element type and intrinsic categories visiting the typed constant.
- `finalizeOpenMPLowering()` at lines 6897-6914 processes deferred declare-target information and applies module-level OpenMP `requires` attributes if device code was found.
- Dummy-scope and dummy-symbol helpers at lines 6916-6944 maintain `dummyArgsScope`, `registeredDummySymbols`, and `dummyArgPositions`.
- State fields at lines 6948-7038 define the mutable lowering state owned by `FirConverter`.
- Public bridge APIs at lines 7043-7167 create folding contexts, build/run a PFT, parse MLIR source files, initialize an MLIR module with target/codegen attributes, unregister diagnostics in the destructor, and emit cleanup code into an arbitrary region.

## Control Flow

Function lowering is centered on `lowerFunc()`. It sets source position and `currentFunctionUnit`, iterates every active entry point, calls `startNewFunction()`, lowers each evaluation in `funit.evaluationList` through `genFIR(eval)`, and finalizes with `endNewFunction()`. After all entries, it resets active entry/current function and recursively lowers contained internal procedures.

`startNewFunction()` has a long setup sequence:

1. Pushes function and OpenACC context scopes.
2. Builds a `CalleeInterface`, adds/maps the entry block, and creates a `FirOpBuilder`.
3. Copies lowering options into the builder and sets function linkage/visibility.
4. Installs floating-point environment cleanup for non-main procedures.
5. Maps dummy/result arguments and debug `USE` statements.
6. Binds parent host-associated symbols and instantiates referenced host-module variables, aggregate stores, local variables, primary results, and deferred alternate results.
7. Creates host-association tuples for internal procedures.
8. Resets dummy registration before later cloning-sensitive transformations.
9. Pre-creates global target blocks, restores insertion to the entry block, initializes alternate-return storage, and branches to alternate-entry code when needed.

Per-evaluation lowering first calls `maybeStartBlock()` unless explicitly told the context is already structured. A structured construct that is a branch target starts at its first nested evaluation block; otherwise the evaluation's own block is used. `startBlock()` emits a fallthrough branch from the previous unterminated block, then chooses the start or end insertion point in the target depending on whether it already contains a terminator.

Function exit in `endNewFunction()` sets the current position to the end statement, emits either main-program exit or procedure exit, clears `funit.finalBlock`, runs local region DCE/unreachable-block cleanup, and resets local converter state. The function/openACC context scopes pushed in `startNewFunction()` are not popped in this visible chunk; that is a cross-chunk lifecycle dependency.

## State and Data Flow

- `builder` is null outside active lowering and non-null during function/global helper lowering. It is allocated with `new` in `startNewFunction()` and `createBuilderOutsideOfFuncOpAndDo()`, then deleted in their corresponding exits.
- `localSymbols` stores symbol-to-IR mappings. It receives dummy/result mappings, host association copies, local variable allocations, alternate-return storage, and temporary OpenACC loop construct scopes.
- `dummyArgsScope` is set once per function by `mapDummiesAndResults()` and reset in `endNewFunction()` or the global-builder helper. `registeredDummySymbols` and `dummyArgPositions` are intentionally short-lived through variable instantiation.
- `funit.finalBlock` may be lazily created by return lowering just before this chunk starts and is reset in `endNewFunction()`.
- `primaryFuncResultStorage`, `deferredFuncResultList`, and `resultArg` coordinate multiple-entry function result storage. Non-primary results either map to a hidden result argument or reuse/convert the primary result allocation.
- `explicitIterSpace` and `implicitIterSpace` are shared with assignment lowering outside this chunk. The analysis methods register FORALL control symbols, expression bases, assignment boundaries, WHERE mask variables, and cleanup callbacks.
- OpenMP state is stored in `ompDeviceCodeFound` and `ompDeferredDeclareTarget`; `finalizeOpenMPLowering()` mutates device-code state after deferred declaration processing.
- `literalNamesMap`, `literalExprsStorage`, and `uniqueLitId` store uniqued names for constant expressions, although this chunk only includes the mangling-prefix helper and the field declarations.
- `mlirSymbolTable` is maintained as the module symbol table used by function/global creation and builder operations.

## Dependencies

This chunk depends heavily on APIs defined earlier in `Bridge.cpp` or in other lowering components:

- Earlier `FirConverter` helpers: `mapBlockArgToDummyOrResult()`, `genBranch()`, `genConstructExitBranch()`, `genExitRoutine()`, `genFIRProcedureExit()`, `copySymbolBinding()`, `lookupSymbol()`, `getSymbolAddress()`, `addSymbol()`, `genType()`, `getCurrentLocation()`, `createFIRExpr()`, `getAltReturnResult()`, and bridge accessors.
- PFT and semantic APIs: `FunctionLikeUnit`, `ModuleLikeUnit`, `BlockDataUnit`, `Evaluation`, `Variable`, `getScopeVariableList()`, `getHostModuleVariableList()`, `stmtSourceLoc()`, symbol flags/details, host-association helpers, and `CalleeInterface`.
- FIR/HLFIR/MLIR APIs: `fir::FirOpBuilder`, `fir::DummyScopeOp`, `fir::StoreOp`, `fir::CallOp`, `fir::ConvertOp`, `fir::CoordinateOp`, `fir::runtime::*`, `fir::factory::*`, `mlir::func::FuncOp`, `mlir::Region`, `mlir::Block`, `mlir::IRRewriter`, `mlir::eraseUnreachableBlocks()`, `mlir::runRegionDCE()`, `mlir::ModuleOp`, `mlir::parseSourceFile()`, and `hlfir::YieldOp::ensureTerminator()`.
- Lowering libraries: `ConvertVariable` for `instantiateVariable()`, `defineCommonBlocks()`, `defineModuleVariable()`, and `createIntrinsicModuleGlobal()`; OpenMP lowering for `genOpenMPSymbolProperties()`, `markOpenMPDeferredDeclareTargetFunctions()`, and `genOpenMPRequires()`; expression lowering for explicit/implicit iteration-space consumption.
- Runtime and target metadata: libm/fenv factory calls, underflow runtime calls, target subnormal flushing characteristics, target CPU/features/data layout, relocation/PIE/codegen options, and Flang version/command-line attributes.

## Risks and Edge Cases

- `mapDummiesAndResults()` skips `PassBy::AddressAndLength` for `BIND(C)` by returning before mapping. This is presumably intentional ABI handling, but it means downstream symbol lookup must not require that mapping in such cases.
- `setDummyArgsScope()` asserts there is no existing scope. If multiple entry points or nested helper lowering reuse `FirConverter` state incorrectly, this will trip; the reset in `endNewFunction()` is therefore critical.
- Multiple-entry result handling includes a FIXME and TODO-style comments. Alternate result storage uses bit-width assertions and `fir.convert`; this is assert-only protection and may not produce graceful diagnostics for invalid or unexpected result-type combinations.
- `manageFPEnvironment()` captures `builder` in cleanup lambdas by value through `[=]`, but the captured value is the pointer to the active builder. Correctness depends on cleanup execution before `builder` is deleted and while insertion is at the final exit path.
- `createBuilderOutsideOfFuncOpAndDo()` relies on a temporary function context and manual `dropAllReferences()`/`erase()`. Any callback that leaves references to the dummy function or assumes procedure context would be fragile.
- `eraseDeadCodeAndBlocks()` deliberately avoids folding/code motion because of `omp.target` boundaries. Adding more cleanup here would risk moving operations across OpenMP outlining boundaries.
- `startBlock()` inserts a branch from any unterminated current block before moving. If the caller uses it after an operation that should remain unterminated for region-specific terminators, it may introduce unintended control flow.
- `addMaskVariable()` initializes ragged-array headers field-by-field because no zero initializer is used. Field ordering is tied to `getRaggedArrayHeaderType()`, so changes in that factory type must be reflected here.
- `addMaskVariable()` attaches deallocation to `explicitIterSpace.outermostContext()`. It assumes WHERE mask allocation happens while an explicit iteration-space context exists; misuse outside that context could fail or attach cleanup to the wrong lifetime.
- `createIntrinsicModuleDefinitions()` assumes the intrinsic module scope is the first global child after walking from the first PFT unit's parent. This is a structural assumption about semantic scope layout.
- `lowerModuleDeclScope()` emits a `TODO` for non-allocatable saved coarrays outside the main program, making that source pattern unsupported in this path.
- The constructor's optional diagnostic handler prints diagnostics directly to `llvm::errs()` and always returns success, so it changes diagnostic presentation globally for this context while registered.

## Unresolved Cross-Chunk References

- The start of the visible return-statement lowering is outside this range. Lines 5922-5946 depend on earlier code that establishes `loc`, `funit`, `stmt`, and return-result behavior before alternate-return storage and final-block branching.
- `FirConverter::run()` is referenced by `LoweringBridge::lower()` but only its location was outside this chunk. It determines top-level ordering among intrinsic module definitions, common blocks, modules, functions, and final OpenMP processing.
- Function/openACC context scope popping is not visible here, despite `startNewFunction()` pushing scopes. The matching cleanup is likely in code outside this range or in context destructors and should be verified when merging file-level behavior.
- OpenACC-specific helpers used near the range boundary and in `genFIR(eval)` (`isInOpenACCLoop()`, `setInsertionPointAfterOpenACCLoopIfInside()`, `genEarlyReturnInOpenACCLoop()`, `openAccCtx()`) are defined elsewhere and control important region-sensitive behavior.
- Assignment lowering that consumes `explicitIterSpace`/`implicitIterSpace` appears earlier in `Bridge.cpp` around assignment statement lowering. This chunk only performs the analysis and state setup.
- `getConstantExprManglePrefix()` is included here, but the call sites that populate `literalNamesMap`, own `literalExprsStorage`, and increment `uniqueLitId` are outside the range.
- Module/common/global creation details are delegated to `ConvertVariable.cpp`; this chunk only schedules those operations and supplies a builder context.
- Deferred OpenMP declare-target information is accumulated outside this chunk; `finalizeOpenMPLowering()` only consumes it.

