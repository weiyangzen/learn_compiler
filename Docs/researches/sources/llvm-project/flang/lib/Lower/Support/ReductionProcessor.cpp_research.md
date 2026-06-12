# Research: sources/llvm-project/flang/lib/Lower/Support/ReductionProcessor.cpp

## Purpose

`ReductionProcessor.cpp` creates and reuses OpenMP and FIR reduction declarations, lowers reduction variable operands, chooses by-value versus by-reference passing, builds reduction initializer/allocation/cleanup regions, and emits scalar or boxed-array combiner regions.

It supports both OpenMP reduction clauses (`mlir::omp::DeclareReductionOp`) and `DO CONCURRENT` reductions (`fir::DeclareReductionOp`) through templates and explicit instantiations.

## Important APIs and Data Structures

- `ReductionProcessor::processReductionArguments` is the main entry point for lowering reduction symbols and declaration symbol references.
- `createDeclareReduction`, `createDeclareReductionHelper`, and `createReductionAllocAndInitRegions` build declaration operations and their regions.
- `getReductionType` maps OpenMP intrinsic operators, intrinsic procedure designators, and FIR reduce enums to `ReductionIdentifier`.
- `supportedIntrinsicProcReduction` recognizes intrinsic procedure reductions for `max`, `min`, `iand`, `ior`, and `ieor`.
- `getReductionName` builds type-qualified, by-ref-sensitive symbol names.
- `getReductionInitValue` and `getOperationIdentity` provide identity values.
- `createScalarCombiner`, `genCombiner`, and `genBoxCombiner` emit reduction operations for trivial scalars, complex values, logicals, integer bit operations, min/max, and boxed arrays/scalars.
- The hidden `force-byref-reduction` flag forces all reductions through by-reference handling.

## Control Flow

`processReductionArguments` first validates OpenMP reduction operators. Unsupported procedure designators must correspond to an existing user-defined reduction declaration in the module. For `DO CONCURRENT`, it temporarily moves insertion before the containing `fir.do_concurrent` so reduction declarations are emitted at a valid location.

For each reduction symbol, it reuses a cached value when provided, otherwise obtains the symbol address, strips HLFIR declarations to their base, boxes array variables so the combiner can recover extents, allocates references for box values, converts the result to a stable reference type, records whether the variable should be passed by reference, and optionally caches the final SSA value.

For each lowered variable, it chooses an intrinsic or custom reduction declaration symbol. Intrinsic OpenMP operators generate or reuse named reduction declarations unless a user-defined declaration with the same name already exists. Procedure-designator reductions either reference custom declarations directly or map supported intrinsic procedures to built-in reduction identifiers. Declaration creation builds initializer and allocation regions, optional cleanup through `PrivateReductionUtils`, a reduction combiner region, and for by-ref boxed reductions a data-pointer-pointer region that yields the box base-address field offset.

## Dependencies

The file depends on OpenMP clause wrappers, semantic symbols, `AbstractConverter`, type conversion/kind mapping, symbol maps, HLFIR/FIR builders and type utilities, complex builder support, `PrivateReductionUtils`, OpenMP and FIR reduction dialect operations, and MLIR arithmetic operations.

It depends on FIR type predicates to decide triviality, reference unwrapping, boxed array handling, character reference wrapping, logical operation emission, and type-qualified reduction symbol naming.

## Integration Points

- OpenMP construct lowering calls `processReductionArguments<mlir::omp::DeclareReductionOp>` to produce reduction operands, by-ref flags, and symbol references for OpenMP operations.
- `DO CONCURRENT` lowering calls the `fir::DeclareReductionOp` instantiation with FIR reduce enums.
- By-reference region generation delegates nontrivial initialization and cleanup to `populateByRefInitAndCleanupRegions` in `PrivateReductionUtils.cpp`.
- Composite OpenMP constructs can pass a reduction variable cache so outer and inner wrappers reuse the same SSA values.
- User-defined declare-reduction support integrates by looking up existing declaration symbols in the MLIR module.

## Risks

Reduction correctness depends on choosing the same value representation across variable operands, declaration types, initializer regions, combiner regions, and cleanup. Arrays are forced through boxes and references; boxed values are converted to allocas because reduction declaration verifiers cannot accept boxes by value. Mistakes here can create verifier errors or incorrect runtime data sharing.

Support is intentionally limited. Subtract, identity-only, user-defined operator generation, some intrinsic identifiers, unsupported scalar types, unsupported boxed types, unknown-shape boxes without heap/pointer wrappers, and boxed derived reductions hit TODO paths. Min/max identity for integers uses signed extrema, so unsigned-like semantics would require care.

By-reference reductions share complex lifetime handling with privatization utilities. Derived types are forced by reference because custom combiners operate by side effect. Cached reduction variables are important for composite constructs; failing to reuse them can break IR mapping between outer and inner loop wrappers.

## Test and Build Signals

Tests should cover OpenMP reductions for `+`, `*`, logical `.and.`, `.or.`, `.eqv.`, `.neqv.`, intrinsic `max`, `min`, `iand`, `ior`, `ieor`, and matching `DO CONCURRENT` reduce enums. Types should include integers, reals, complex, logicals, references, arrays, boxed allocatables/pointers, characters where supported, and derived-type custom reductions.

IR checks should verify generated reduction declaration names, symbol reuse, by-ref suffixes, identity constants, scalar combiner ops, boxed array loop nests, initializer/allocation/cleanup regions, data-pointer-pointer regions for boxes, custom declaration lookup, reduction variable caching in composite constructs, and insertion placement around `fir.do_concurrent`.
