# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FIROps.cpp

## Purpose

`FIROps.cpp` supplies the hand-written C++ behavior for Flang's FIR MLIR dialect operations. The generated operation classes are included at the end from `FIROps.cpp.inc`, while this file adds custom parsers/printers, builders, verifiers, folders, canonicalization patterns, side-effect models, region-branch behavior, memory-promotion hooks, and utility helpers that cannot be expressed solely in TableGen.

The file is central to preserving FIR invariants for allocation, descriptors, array views, Fortran control flow, globals, type descriptors, do-concurrent constructs, and Fortran-specific attributes such as optional, volatile, target, host-association, and procedure flags.

## Important APIs and Data Structures

- Allocation APIs: `fir::AllocaOp` and `fir::AllocMemOp` share `parseAllocatableOp`, `printAllocatableOp`, `verifyInType`, and `verifyTypeParamCount`. They validate incomplete sequence types, LEN parameters, and the distinction between stack `!fir.ref<T>` and heap `!fir.heap<T>`.
- Memory-promotion interfaces: `AllocaOp::getPromotableSlots`, `LoadOp`, `StoreOp`, and `DeclareOp` implement MLIR memory slot promotion behavior. `DeclareValueOp` is emitted to preserve debug/value declaration information after promotion.
- Array and coordinate APIs: `ArrayCoorOp`, `ArrayLoadOp`, `ArrayMergeStoreOp`, `ArrayFetchOp`, `ArrayAccessOp`, `ArrayUpdateOp`, `ArrayModifyOp`, `CoordinateOp`, `ShapeOp`, `ShapeShiftOp`, `ShiftOp`, and `SliceOp` check ranks, slices, type parameters, component paths, and shape compatibility.
- Descriptor and box APIs: `BoxAddrOp`, `BoxDimsOp`, `BoxRankOp`, `BoxEleSizeOp`, `EmboxOp`, `EmboxCharOp`, `EmboxProcOp`, `ReboxOp`, `ReboxAssumedRankOp`, `BoxOffsetOp`, `IsContiguousBoxOp`, `BoxTotalElementsOp`, and `IsAssumedSizeExtentOp` model FIR descriptor creation, inspection, offset semantics, speculative safety, and canonical folding.
- Conversion APIs: `BitcastOp`, `VolatileCastOp`, `ConvertOp`, `CharConvertOp`, and logical ops verify legal type conversions, volatility preservation under the `strict-fir-volatile-verifier` option, vector compatibility, record compatibility, and simple constant folds.
- Call and dispatch APIs: `CallOp`, `DispatchOp`, `TypeInfoOp`, `TypeDescOp`, and `DTEntryOp` cover direct/indirect calls, callee rewriting, procedure attributes, dispatch tables, and type metadata.
- Region/control-flow APIs: `IfOp`, `DoLoopOp`, `IterWhileOp`, `ResultOp`, `SelectOp`, `SelectCaseOp`, `SelectRankOp`, `SelectTypeOp`, `DoConcurrentOp`, and `DoConcurrentLoopOp` provide custom assembly, successor operand slicing, loop-carried value checks, terminator verification, and region branch interfaces.
- Globals and records: `GlobalOp`, `GlobalLenOp`, `FieldIndexOp`, `LenParamIndexOp`, `InsertOnRangeOp`, `InsertValueOp`, and `StringLitOp` implement global initialization syntax, derived type field/length indexing, aggregate updates, and string literal parsing.
- Attribute helpers: `valueMayHaveFirAttributes`, `valueHasFirAttribute`, `anyFuncArgsHaveAttr`, `hasHostAssociationArgument`, `isDummyArgument`, and `applyPathToType` reason about Fortran variable attributes and projected element types.
- External interface registration: `FIROpsDialect::registerOpExternalInterfaces` attaches OpenMP declare-target default behavior to `fir.global`.

## Control Flow

The file is organized by operation sections. Each section usually provides a verifier first, then parser/printer/builders/folders/canonicalizers as needed. Shared static helpers near the top enforce common allocation, type-parameter, volatility, box-absence, and OpenACC attribute propagation behavior.

Parsing and printing flow is heavily custom for FIR's assembly syntax. Allocation ops parse an input type, optional LEN parameters, optional shape operands, and then construct a wrapped result type. Call ops distinguish direct calls from indirect function-typed operands and maintain argument/result attributes when the callee form changes. Select-like terminators use arrays of case attributes and dense offset arrays to slice compare operands and successor operands.

Verification is conservative and usually rejects FIR that cannot be lowered unambiguously. Array and shape operations check rank agreement; descriptor operations reject invalid scalar/array combinations; loop operations check block argument/result arity; select operations check case counts and successor operand grouping; do-concurrent operations require a `fir.do_concurrent.loop` terminator.

Canonicalization is localized. `SimplifyArrayCoorOp` pulls `fir.embox` or `fir.rebox` producers into `fir.array_coor` when ranks, shape/slice semantics, OpenACC data regions, and CUDA kernel boundaries permit. Other patterns fold descriptor size queries for statically known element types, simplify scalar contiguity/element-count queries, remove redundant conversions/bitcasts, and reconstruct complex arithmetic from frontend aggregate insert/extract patterns.

## Dependencies

This file depends on FIR dialect headers for operation declarations, attributes, types, CUDA kernel interfaces, support utilities, kind mapping, and FIR context helpers. It also depends on MLIR core IR APIs, parser/printer APIs, pattern rewriting, region branch/successor machinery, memory effects, data layout interfaces, function ops, arithmetic/common folding helpers, OpenACC, OpenMP, and LLVM utilities such as `TypeSwitch`, `SmallVector`, and command-line options.

Generated dependencies are visible through:

- `CanonicalizationPatterns.inc`, included in an anonymous namespace near the top.
- `FIROps.cpp.inc`, included after defining `GET_OP_CLASSES` at the end.

The source also references operation families through macros such as `ACC_DATA_ENTRY_AND_INIT_OPS`, `ACC_COMPUTE_AND_DATA_CONSTRUCT_OPS`, and `ACC_DATA_ENTRY_OPS`, so OpenACC operation taxonomy is part of its compile-time contract.

## Integration Points

- FIR lowering and optimization pipelines rely on the verifiers here to reject malformed descriptor, array, global, and loop IR before later lowering stages.
- Canonicalization integrates with MLIR pattern infrastructure via `getCanonicalizationPatterns` methods for `ArrayCoorOp`, `ConvertOp`, `BoxEleSizeOp`, `InsertValueOp`, `IsContiguousBoxOp`, `BoxTotalElementsOp`, and `IsAssumedSizeExtentOp`.
- MLIR memory promotion integrates through `PromotableAllocationOpInterface` and memory-slot methods on `AllocaOp`, `LoadOp`, `StoreOp`, and `DeclareOp`.
- MLIR memory effects integrate through `getEffects` implementations for array loads/stores, FIR load/store, box-rank/rebox assumed-rank reads, pack/unpack temporaries, and volatility-aware memory effects.
- Region and loop analysis integrate through `getLoopRegions`, `RegionBranchOpInterface`-style methods on `IfOp`, yielded-value mutation hooks, and source/result mapping helpers on loops and conditionals.
- OpenACC and CUDA integration appears in `mayBeAbsentBox`, attribute propagation, and `SimplifyArrayCoorOp` guards that avoid folding through data-entry operations or across CUDA kernel boundaries.
- OpenMP integration appears in copied verifier logic for locality/reduction-like FIR ops and in `FIROpsDialect::registerOpExternalInterfaces`, which attaches declare-target behavior to `fir.global`.
- Symbol-table integration is provided by `createFuncOp` and `createGlobalOp`, which reuse existing symbols when possible and create private symbols otherwise.

## Risks

- `SimplifyArrayCoorOp` is high risk because it rewrites descriptor-backed array access semantics. It must preserve rank reduction, lower-bound adjustments, shape/slice compatibility, type parameters, OpenACC data legality, and CUDA descriptor boundaries.
- Volatility handling is partly gated by `strict-fir-volatile-verifier`. Behavior can differ depending on this command-line option, so tests that pass without strict verification may still hide volatility-loss bugs.
- Optional box speculation is conservative. `mayBeAbsentBox` walks through Fortran variable/view interfaces, ACC block arguments, load/rebox/embox cases, and defaults to "may be absent" when provenance is unknown. Incorrect provenance modeling can either block optimizations or permit unsafe speculation.
- Parser/printer code depends on dense offset attributes and operand segment sizes staying synchronized. Select, select_case, select_rank, select_type, do_loop, iter_while, and do_concurrent_loop all have arity-sensitive custom assembly.
- Several verifiers intentionally accept limited cases or include TODOs for incomplete semantics, such as constant offset computation, tuple/record dynamic coordinate validation, array_coor shape limitations, full contiguity proof, and pack/unpack constraints.
- Attribute lookup for Fortran properties is intentionally partial. `valueCheckFirAttributes` returns unknown for unhandled provenance, causing `valueMayHaveFirAttributes` to be conservative and `valueHasFirAttribute` to be false.
- Memory promotion through `fir.declare` is restricted to single-block use cases because direct defining blocks are not visible through declarations. Relaxing this without improving mem2reg integration risks missing phi nodes.

## Test and Build Signals

- This file is built as part of the FIR dialect implementation and requires generated TableGen output for `FIROps.cpp.inc` and generated canonicalization patterns.
- Strong test signals should include FIR parser/printer round trips for custom assembly forms: allocation, calls, globals, field/len indices, select/select_case/select_type, loops, `if`, prefetch, strings, and do-concurrent loops.
- Verifier tests should cover negative cases for allocation LEN parameters, incomplete sequence allocation, array rank mismatches, invalid slices with substrings, invalid descriptor/source combinations, volatile conversion mismatches under strict verification, loop result arity mismatches, and malformed select successor groups.
- Canonicalization tests should cover `array_coor` folding through `embox`, `rebox`, and `box_addr`, including rejection cases for rank reshaping, substring slices, OpenACC data entries, and CUDA kernel boundaries.
- Memory-effect and promotion tests should cover `fir.load`, `fir.store`, `fir.declare`, volatile memory effects, promotable static allocas, and the single-block declaration promotion limitation.
- Descriptor-fold tests should cover scalar `is_contiguous_box`, scalar `box_total_elements`, assumed-size extent constructor folding, `box_elesize` with statically sized element types, and dynamic-size cases that must not fold.
- I did not run a build or test suite for this research item; the signals above are derived from the operation implementations and verifier/canonicalizer behavior in the source file.
