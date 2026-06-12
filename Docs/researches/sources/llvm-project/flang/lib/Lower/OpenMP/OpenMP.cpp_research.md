# Research: sources/llvm-project/flang/lib/Lower/OpenMP/OpenMP.cpp

## Purpose

`OpenMP.cpp` is the main Flang lowering implementation that turns parsed Fortran OpenMP constructs into FIR/HLFIR plus MLIR OpenMP dialect operations. It handles executable OpenMP constructs, many declarative constructs, symbol-level OpenMP properties, OpenMP target/offload data mapping, delayed privatization wiring, loop wrapper generation, and module-level OpenMP metadata such as `requires`.

The file sits behind the public lowering entry points declared by `flang/Lower/OpenMP.h`, especially `Fortran::lower::genOpenMPConstruct`, `genOpenMPDeclarativeConstruct`, `genOpenMPSymbolProperties`, `genThreadprivateOp`, `genDeclareTargetIntGlobal`, `genOpenMPRequires`, deferred declare-target helpers, and declare-mapper materialization.

## Important APIs and Data Structures

The core lowering API is `genOMPDispatch`, which consumes a `ConstructQueue` entry and routes each leaf directive to a generator. Compound and combined constructs are expected to have been decomposed into leaf entries before dispatch, and some composite sequences are detected again by `genOMPCompositeDispatch`.

`OpWithBodyGenInfo` packages all shared state needed to build region-owning OpenMP ops: the converter, symbol map, semantics context, source location, PFT evaluation, leaf directive, clause list, optional `DataSharingProcessor`, optional entry block argument metadata, optional custom region-entry callback, and flags for skeleton-only generation and privatization. `genOpWithBody` and `createBodyOfOp` use this structure to create the MLIR op, build its region, lower nested operations, install terminators, and run privatization step 2.

`ObjectEntryBlockArgs` and `ObjectEntryBlockArgsEntry` describe the relationship between Fortran symbols and OpenMP region entry block arguments for clause families such as `has_device_addr`, `map`, `private`, `reduction`, `task_reduction`, `in_reduction`, `use_device_addr`, and `use_device_ptr`. `bindEntryBlockArgs` uses this metadata to rebind Fortran symbols to block arguments while preserving FIR extended-value shape information for boxes, arrays, characters, and mutable boxes.

`HostEvalInfo` and `HostEvalInfoStackFrame` carry target-region host-evaluated operands. `processHostEvalClauses` fills loop bounds, steps, `num_teams`, `num_threads`, and `thread_limit` values that must be evaluated on the host for target teams/SPMD forms. Later clause generation applies the stored values to `omp.loop_nest`, `omp.parallel`, or `omp.teams`, and `genBodyOfTargetOp` binds the target op's `host_eval` block arguments.

`SectionsConstructStackFrame` temporarily stores the parser-level `OpenMPSectionsConstruct` while lowering `sections`, because the lowering needs the individual section parse blocks to create nested `omp.section` operations.

The file relies heavily on `ClauseProcessor` to convert normalized OpenMP clauses into MLIR operand structs such as `mlir::omp::ParallelOperands`, `TargetOperands`, `LoopNestOperands`, `WsloopOperands`, `SimdOperands`, `TeamsOperands`, and declare/data operands. `DataSharingProcessor` handles immediate and delayed private/reduction data-sharing setup.

Other important local helpers include `extractMappedBaseValues`, `getImplicitMapTypeAndKind`, `genLoopVars`, `genCanonicalLoopNest`, `processReductionCombiner`, `genOpenMPDeclareMapperImpl`, `markDeclareTarget`, and `DynamicSubstringVisitor`.

## Control Flow

Executable lowering begins when `genOpenMPConstruct` opens a symbol-map scope and visits the parser variant with `genOMP`. The visitor for block, loop, standalone, sections, critical, atomic, and related constructs builds a `List<Clause>` via `makeClauses`, constructs a `ConstructQueue` with `buildConstructQueue`, then calls `genOMPDispatch`.

`genOMPDispatch` creates a statement context, checks whether the current queue item is loop-associated, and first gives composite lowering a chance to match sequences such as `distribute parallel do`, `distribute parallel do simd`, `distribute simd`, `do simd`, and `taskloop simd`. If no composite path matches, a large switch calls the standalone generator for the directive. After creating an operation, it finalizes the statement context after the new op and pops any loop-specific symbol scope.

For region-owning ops, most generators call `genOpWithBody`, which creates the MLIR OpenMP op and delegates to `createBodyOfOp`. `createBodyOfOp` creates the region entry block, binds entry block args, inserts a temporary marker, creates unstructured blocks if necessary, runs `DataSharingProcessor::processStep1` when needed, handles threadprivate and copyin for `parallel`, recursively dispatches nested queue entries or lowers nested PFT evaluations, normalizes region exits through a unique exit block when needed, emits the correct OpenMP terminator, and finally runs privatization step 2.

Loop-associated constructs generally build one or more wrapper ops, then create a nested `omp.loop_nest`. `genLoopNestClauses` obtains collapse bounds and induction variables, possibly from `HostEvalInfo`. `genLoopVars` creates entry block arguments for induction variables and stores each argument into the original Fortran loop variable. Composite wrappers use `IRMapping` so inner wrapper operands can be remapped to outer wrapper block arguments without illegal `hlfir.declare` placement.

Target lowering is a larger path. `genTargetOp` pushes a `HostEvalInfoStackFrame` on host compilation, processes explicit target clauses, rewrites `is_device_ptr` into duplicated map-info values plus synthesized `has_device_addr` entries, runs delayed target privatization step 1, collects dynamic substring symbols, applies implicit OpenMP data-mapping rules over all symbols referenced in the region, creates `omp.target`, extracts base values for entry-block arguments, then calls `genBodyOfTargetOp`. The body generator binds target block args, binds host-eval operands, creates common-block member accessors inside the target region, handles cloned/mapped outside values, lowers nested content, and runs data-sharing step 2.

Declarative lowering is handled by separate `genOMP` overloads. `declare target` marks functions/globals immediately when their MLIR symbol exists or records deferred work through public helper paths. `declare reduction` creates `omp.declare_reduction` operations through `ReductionProcessor`. `declare simd` emits `omp.declare_simd` when the directive belongs to the procedure currently being lowered. `declare mapper` emits `omp.declare_mapper` and `omp.declare_mapper.info` operations, and imported module mappers can be materialized later by walking module scopes.

## Dependencies

This file depends on nearby Flang OpenMP lowering helpers: `Atomic.h`, `ClauseProcessor.h`, `DataSharingProcessor.h`, `Decomposer.h`, and `Utils.h`. These provide atomic lowering, clause conversion, data-sharing analysis, construct decomposition, map-info helpers, default mapper helpers, loop utilities, and terminator utilities.

It uses Flang lowering infrastructure from `flang/Lower`, including `AbstractConverter`, `Bridge`, expression and call conversion, HLFIR conversion, variable conversion, directive common code, PFT evaluations, statement contexts, reduction processing, and symbol maps. It also uses FIR and HLFIR builder/value abstractions such as `fir::FirOpBuilder`, `fir::ExtendedValue`, `fir::BoxValue`, `fir::MutableBoxValue`, `hlfir::DeclareOp`, `hlfir::AssignOp`, and helper functions for common blocks and global definitions.

Parser and semantics dependencies include parse-tree OpenMP nodes, parser OpenMP utilities, semantic OpenMP directive sets, semantic tools, expression analysis, source names, symbol flags, mapper details, declare-target details, and language OpenMP options.

MLIR dependencies include the OpenMP dialect operation and operand classes, control-flow branch ops, state-stack support, region utilities, type interfaces, and operation creation APIs. LLVM ADT utilities are used throughout for `SmallVector`, `SetVector`, `DenseMap`, `SmallPtrSet`, `zip`, `enumerate`, and variant visitation support.

## Integration Points

`genOpenMPConstruct` is the executable construct entry point used by the lowering bridge for parsed OpenMP constructs. It is responsible for scoping around the entire construct and delegates all detailed lowering to this file's visitor and dispatch network.

`genOpenMPDeclarativeConstruct` is the declarative construct entry point. It also calls `genNestedEvaluations` afterward, so declarations that occur in specification contexts can coexist with nested lowered content.

`genOpenMPSymbolProperties`, `genThreadprivateOp`, and `genDeclareTargetIntGlobal` integrate OpenMP attributes discovered on symbols with variable instantiation. They create `omp.threadprivate` operations or internal globals for main-program variables that need global storage for threadprivate or declare-target lowering.

Target/offload integration is through `mlir::omp::OffloadModuleInterface`, `mlir::omp::DeclareTargetInterface`, `omp.requires` module flags, `omp.map.info` values, mapper symbols, and block arguments on `omp.target` and `omp.target_data`.

Loop integration is through `omp.loop_nest`, loop wrapper interfaces, canonical loop operations, and CLI-based transformation operations for tile, fuse, and unroll. The file also bridges Fortran loop variables into MLIR block arguments by storing loop argument values back into HLFIR entities.

Reduction integration is through `ReductionProcessor`, which builds reduction declarations and reduction variable operands used by `parallel`, `do`, `simd`, `sections`, `scope`, `taskloop`, `taskgroup`, and composite wrappers.

## Risks

Target data mapping is high risk. The implicit mapping logic must avoid duplicate symbols, common-block members, host-associated aliases, parameter constants, dynamic substring parameters, pointer-derived aggregates, declare-target link variables, and default mapper interactions. Incorrect filtering can produce missing device data, duplicate `MapInfoOp` ownership, over-mapping, or illegal writes to read-only memory.

Host-evaluated target operands are order-sensitive. `HostEvalInfo::collectValues` and `bindOperands` must remain synchronized, and `processHostEvalClauses` must match OpenMP nesting forms accurately. A mismatch can bind the wrong values to target block arguments or leave illegal host-eval uses inside nested device regions.

Entry block argument binding is type-sensitive. `bindEntryBlockArgs` reconstructs multiple FIR extended-value shapes; missing a case or changing block argument order can misbind boxes, character lengths, arrays, mutable boxes, common blocks, reductions, or device pointer clauses.

Composite loop lowering is sensitive to wrapper ordering and privatization placement. The code intentionally delays binding until `omp.loop_nest` entry creation to avoid invalid `hlfir.declare` placement inside wrappers. Changes to wrapper construction or `DataSharingProcessor` timing can produce invalid IR or wrong reduction/private semantics.

Several paths are explicitly incomplete through `TODO` or `processTODO`, including firstprivate defaultmap behavior, some target clauses, taskwait depend/nowait, loop lastprivate, interchange, taskloop simd, groupprivate, metadirective, dispatch, depobj, interop, allocators, some ordered behavior, and selected loop transformations. Tests may intentionally expect TODO diagnostics for unsupported clauses.

Reduction declaration lowering has special cases for by-reference reductions, derived types, typed assignment, user-defined assignment, and component assignment. The supported type shape is constrained by `isSimpleReductionType`, so richer derived-type reductions remain a risk area.

Unstructured control flow and terminator insertion are delicate. `createBodyOfOp` temporarily inserts terminators, creates empty blocks for unstructured regions, finds unique exits, and inserts branches to a new exit block when needed. Incorrect terminator selection can break OpenMP region verification.

## Test and Build Signals

The main build signal is successful compilation of Flang lowering code against the MLIR OpenMP dialect APIs, because this file directly constructs many operation-specific operand structs and depends on exact operation builder signatures.

Useful runtime/compiler test signals are Flang OpenMP lowering tests that check FIR/HLFIR/MLIR output for `parallel`, `do`, `simd`, `loop`, `teams`, `target`, `target data`, target enter/exit/update, sections, task/taskgroup/taskloop, declare target, declare reduction, declare simd, declare mapper, threadprivate, and `requires`.

Important negative or TODO signals include tests that expect TODO diagnostics for unsupported clauses or directives listed in this file. Those expectations should remain aligned with `processTODO` and `TODO` calls.

Target/offload tests should check explicit maps, implicit maps, defaultmap categories, derived-type default mappers, dynamic substring constants, common blocks, host-associated symbols, `is_device_ptr`, `has_device_addr`, `use_device_ptr` promotion, host-evaluated target teams operands, and declare-target deferred marking.

Loop tests should check collapsed loop bounds, nested loop wrapper composition, reduction variable reuse across `do simd` and `distribute parallel do simd`, implicit SIMD linearization, canonical loop generation for tile/fuse/unroll, and correct loop-variable storage.

Privatization and reduction tests should exercise delayed privatization entry block arguments, common-block privatization, lastprivate sections behavior, copyin in parallel regions, task in-reduction/taskgroup task-reduction operands, and reduction combiners for intrinsic, procedure, derived-type, and component-assignment cases.
