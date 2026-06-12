# Research: sources/llvm-project/flang/lib/Lower/OpenACC.cpp

## Purpose

`OpenACC.cpp` is Flang lowering's main implementation file for translating parsed and semantically checked Fortran OpenACC constructs into FIR/HLFIR plus MLIR OpenACC dialect operations. It handles block, combined, loop, standalone, wait, cache, atomic, declare, and routine constructs, and exposes utility entry points used by the general Fortran lowering pipeline when it needs to recognize OpenACC context, create region terminators, lower implicit DO loops as `acc.loop`, or attach declare allocation/deallocation actions.

The file's output is not runtime code directly. It constructs MLIR operations such as `acc.parallel`, `acc.kernels`, `acc.serial`, `acc.data`, `acc.host_data`, `acc.loop`, `acc.enter_data`, `acc.exit_data`, `acc.update`, `acc.wait`, `acc.atomic.*`, `acc.declare_enter`, `acc.declare_exit`, `acc.routine`, `acc.cache`, and the associated data entry/exit operations. It also creates recipe references for private, firstprivate, and reduction variables through FIROpenACC helper utilities.

## Important APIs and Data Structures

The primary public lowering entry points are:

- `Fortran::lower::genOpenACCConstruct(...)`: dispatches a parsed `OpenACCConstruct` variant to block, combined, loop, standalone, cache, wait, atomic, or no-op end construct lowering and returns an optional loop exit condition value for early-return handling.
- `Fortran::lower::genOpenACCDeclarativeConstruct(...)`: lowers standalone declarative `!$acc declare` constructs and intentionally ignores parser-level routine constructs here because routine info is handled from semantic routine metadata.
- `Fortran::lower::genOpenACCRoutineConstruct(...)`: converts semantic `OpenACCRoutineInfo` records into module-level `acc.routine` ops and routine metadata on the target `func.func`.
- `Fortran::lower::genOpenACCLoopFromDoConstruct(...)`: opportunistically lowers ordinary `do` or `do concurrent` constructs inside OpenACC compute constructs or OpenACC routines into `acc.loop`.
- Context helpers such as `isInOpenACCLoop`, `isInsideOpenACCComputeConstruct`, `isInsideOpenACCRoutine`, `shouldLowerDoConstructAsAccLoop`, `setInsertionPointAfterOpenACCLoopIfInside`, `genEarlyReturnInOpenACCLoop`, and `genOpenACCRegionExitBranch`.
- Declare-action attachment hooks: `attachDeclarePostAllocAction`, `attachDeclarePreDeallocAction`, and `attachDeclarePostDeallocAction`.

Key internal data structures and helpers include:

- `AccDataMap`: tracks symbols and component references that appear in data clauses and remaps them inside OpenACC regions to the SSA values produced by corresponding data entry operations. Its `remapDataOperandSymbols` method clones or recreates `hlfir.declare` operations, handles common block members, handles base-box/raw-address mismatches, preserves dummy-scope information, and installs component overrides.
- `createDataEntryOp<Op>`: common constructor for data entry-like ops. It assembles operand segments for base address, pointer pointer placeholder, bounds, and async operands; sets the OpenACC variable name, structured/implicit flags, data clause, var type, async device-type attributes, async-only attributes, and data-clause modifiers.
- `genDataOperandOperations<Op>` and `genDeclareDataOperandOperations<EntryOp, ExitOp>`: parse object lists, analyze designators, gather address/bounds via `gatherDataOperandAddrAndBounds`, create clause-specific data entry ops, optionally attach declare attributes, and record remapping state.
- `genDataExitOperations<EntryOp, ExitOp>`: emits matching copyout/delete/detach/update-host operations after structured or unstructured data regions.
- `createRegionOp<Op, Terminator>` and `createSimpleOp<Op>`: shared constructors for region operations and flat operations with operand segment attributes.
- `getReductionOperator`, `isSupportedReductionType`, and `genReductions`: map parser reduction operators and operand types to MLIR OpenACC reduction operators and attach generated reduction recipes.
- Loop helpers including `visitLoopControl`, `processDoConcurrentLocalitySpecs`, `processDoLoopBounds`, `privatizeIv`, `buildACCLoopOp`, and `createLoopOp`.

Several command-line switches gate lowering behavior:

- `openacc-generate-default-bounds`
- `openacc-stride-include-lower-extent`
- `openacc-do-loop-to-acc-loop`
- `openacc-do-loop-to-acc-loop-in-acc-routine`
- `openacc-remap-symbols`

## Control Flow

Top-level construct lowering is a variant dispatch. `genOpenACCConstruct` visits the parser node and calls the matching `genACC` overload. Block constructs dispatch by directive kind: `parallel`, `serial`, and `kernels` use `createComputeOp`; `data` uses `genACCDataOp`; `host_data` uses `genACCHostDataOp`. Combined constructs create an outer compute op followed by an inner loop op and annotate both with combined-construct metadata.

Compute lowering is split into two clause passes. `createComputeOp` first processes clauses whose operands are associated with current `device_type` state, such as `async`, `wait`, `num_gangs`, `num_workers`, and `vector_length`. It then processes device-independent clauses including `if`, `self`, data movement clauses, `private`, `firstprivate`, reductions, and default clauses. It assembles operand segments, creates the region op, remaps symbols inside the region, emits structured data exits after the region, and restores the builder insertion point.

`genACCDataOp` follows the same broad pattern for `acc.data`, but it omits empty structured data regions unless the directive has default semantics or must be represented as unstructured. `genACCHostDataOp` has additional pre-processing for `use_device` symbols introduced in the host-data scope and remaps those symbols to use device values inside the region.

Loop lowering parses clauses such as `gang`, `worker`, `vector`, `tile`, `private`, `reduction`, `seq`, `independent`, `auto`, `device_type`, and `collapse`. `buildACCLoopOp` extracts or skips loop bounds depending on whether the PFT evaluation is structured. Structured loops produce lower/upper/step operands, IV block arguments, private IV storage, and inclusive-bound attributes. Unstructured loops become container-style `acc.loop` operations with an `unstructured` attribute and no loop-control operands. Default loop parallel mode is inferred from enclosing compute operations and routine metadata.

Atomic lowering handles `read`, `write`, `update`, and `capture` forms. It lowers operand addresses and values, hoists non-atomic RHS subexpressions where needed, creates `acc.atomic.*` ops, and uses expression override maps so the atomic update block represents the old value as the region argument.

Declare lowering has distinct function-scope and module-scope paths. Function-scope declare clauses create `acc.declare_enter` and schedule cleanup logic through the OpenACC statement context to emit `acc.declare_exit` and data exits. Module-scope declare clauses create global constructor/destructor operations around FIR globals, plus helper functions for allocatable/descriptor post-allocation and deallocation actions.

Routine lowering converts semantic routine information into one or more attribute arrays partitioned by device type, creates a unique `acc.routine` symbol if an equivalent one does not already exist, and records it on the target function through the OpenACC routine-info attribute.

## Dependencies

This file depends heavily on Flang lowering infrastructure:

- `AbstractConverter`, `FirOpBuilder`, `StatementContext`, `SymMap`, PFT `Evaluation`, symbol binding, expression lowering, type conversion, name mangling, and common directive helpers.
- FIR/HLFIR operation and type support, including `fir::GlobalOp`, references, boxes, sequence types, heap/pointer types, `hlfir::DeclareOp`, and `hlfir::DesignateOp`.
- OpenACC-specific optimizer utilities from `FIROpenACCUtils.h`, especially recipe creation for private, firstprivate, and reduction operations.
- Parser and semantic tree types for OpenACC clauses, object lists, loop controls, atomic constructs, locality specs, routine metadata, symbols, scopes, common blocks, equivalence sets, and expressions.
- MLIR OpenACC dialect operations, OpenACC utility functions, arith dialect attributes, control-flow dialect support, IR mapping, symbol lookup, and region/block construction APIs.
- LLVM utilities for command-line options, debug logging, scope exits, small vectors, frontend OpenACC enums, and fatal errors.

Because it constructs MLIR directly, the code depends on correct operand segment sizes and operation-specific attributes matching the OpenACC dialect definitions.

## Integration Points

The file integrates with the general Flang lowering pipeline through the public functions in the `Fortran::lower` namespace. General FIR lowering can ask whether it is inside OpenACC, whether a DO construct should be lowered as `acc.loop`, whether a collapsed DO should be skipped, and how to generate a terminator when leaving an OpenACC region. It also provides hooks for allocate/deallocate lowering to attach OpenACC declare action attributes to allocation-related operations.

Symbol integration is central. Data clause lowering produces OpenACC values, and `AccDataMap` rewires subsequent symbol lookups inside regions so body lowering sees the mapped/private/reduced/cached value instead of the original host storage. Common blocks and equivalenced globals are specially handled by finding the relevant FIR global and remapping members from the common block base address.

Module-level declare lowering integrates with FIR globals by creating `acc.global_ctor` and `acc.global_dtor` operations after `fir.global` definitions. Function-level declare lowering integrates with `StatementContext` cleanup so exits are emitted at the correct lexical cleanup point.

Routine integration uses semantic `OpenACCRoutineInfo`, not the parsed routine construct visitor, and records created routine ops on `func.func` through `mlir::acc::RoutineInfoAttr`. Loop lowering later consults this routine metadata, especially to infer `seq` behavior.

## Risks

The largest correctness risks are in operand and attribute bookkeeping. Many operations require operand segment sizes plus device-type parallel arrays, and mismatched vector lengths or wrong segment ordering would produce invalid or semantically wrong MLIR.

Symbol remapping is powerful but fragile. It clones `hlfir.declare`, handles box/raw address conversions, copies dummy scopes, remaps common block members, and installs component overrides. Risks include duplicate or stale symbol bindings, unsupported optional remapping paths, unsupported nested component references, and extra IR for common block members that are not used.

Several code paths still terminate with `TODO`, `llvm_unreachable`, `report_fatal_error`, or `emitFatalError` for unsupported forms. Examples include unsupported reduction types, component reductions, nested DO CONCURRENT under `acc loop`, DO CONCURRENT with collapse, some component declare forms, unstructured DO loops in `acc kernels`, GOTO exits that cross more than one OpenACC region level, and parser-name global constructors outside the supported common-block path.

Unstructured control flow is especially sensitive. `createRegionOp`, collapsed-loop marking, early-return loop results, and `genOpenACCRegionExitBranch` all coordinate with the broader PFT lowering. A wrong collapsed marker or terminator decision can leave malformed regions or duplicate loop lowering.

Global declare handling is split across common blocks, equivalence sets, allocatables/descriptors, module variables, and function-local declare regions. This creates risk around duplicate constructor detection, insertion-point restoration, matching declare enter/exit pairs, and correct handling of `link` where destructor emission is intentionally limited.

The command-line switches also affect behavior. Disabling symbol remapping or changing default bounds/stride behavior can change generated IR shape and optimization assumptions, so tests need to cover both the default path and any supported option-dependent paths.

## Test and Build Signals

Build signals from this source are primarily C++ compile-time and MLIR verifier signals. The file uses many templated helpers over OpenACC op classes; missing op APIs, renamed attributes, changed operand segment conventions, or FIR/HLFIR type interface changes should fail at compile time. Runtime lowering errors usually surface as MLIR verifier failures, fatal lowering errors, or FileCheck mismatches in Flang lowering tests.

The most relevant test signals are expected FIR/HLFIR/MLIR output for:

- `acc.parallel`, `acc.serial`, `acc.kernels`, `acc.data`, and `acc.host_data` regions with data, async, wait, default, if, and self clauses.
- Structured data exits for copy, copyin, copyout, create, no_create, present, attach/detach, update host, and delete paths.
- Loop clauses including gang/worker/vector, tile, collapse, seq/independent/auto inference, combined constructs, `do concurrent` locality specs, privatized IVs, and implicit DO-to-`acc.loop` lowering inside compute regions and routines.
- Atomic read/write/update/capture forms, especially cases requiring RHS hoisting and expression override behavior.
- Function-scope and module-scope `acc declare`, including common blocks, globals, descriptor/allocatable helper functions, declare action attributes, and duplicate constructor avoidance.
- `acc.routine` creation, duplicate routine detection, device-type-specific bind/gang/seq/worker/vector attributes, and `nohost`.
- Cache constructs and subsequent symbol/component rebinding.

Because the file directly manipulates builder insertion points and cleanup callbacks, regression tests should check operation ordering as well as operation presence. Useful negative signals include verifier failures for region terminators, invalid operand segment attributes, missing `acc.yield` versus `acc.terminator`, and unexpected fatal `TODO` paths for supported OpenACC forms.
