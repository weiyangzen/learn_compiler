# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRType.h

## Purpose
This header is the primary C++ API for FIR dialect types. It includes generated type classes from TableGen, adds the shared `BaseBoxType` abstraction for `fir.box` and `fir.class`, and declares a broad set of predicates and type-transformation helpers used by lowering, verification, optimization, ABI handling, and data-layout decisions.

## Important APIs/Data Structures
- `fir::BaseBoxType` provides common descriptor APIs: element type, base address type, inner unwrapping, assumed-rank detection, pointer/allocatable checks, volatility, array inquiry, shape replacement, element replacement, and pointer/allocatable attribute rewriting.
- Generated type classes are pulled in via `FIROpsTypes.h.inc`; their TableGen definitions are in `FIRTypes.td`.
- Type predicates cover FIR/standard type membership, reference and box-like types, pass-by-reference conformance, derived records, C pointer/devptr record names, aggregates, real/integer/vector/complex/character/logical/trivial types, volatile types, pointer/allocatable/polymorphic/assumed-type/assumed-shape cases, boxed records, descriptors, and records with allocatable or descriptor members.
- Unwrapping and transformation helpers include `dyn_cast_ptrEleTy`, `dyn_cast_ptrOrBoxEleTy`, `unwrapSequenceType`, `unwrapRefType`, `unwrapPassByRefType`, `getFortranElementType`, `unwrapSeqOrBoxedSeqType`, `unwrapAllRefAndSeqType`, `unwrapUntilSeqType`, `wrapInClassOrBoxType`, `updateTypeForUnlimitedPolymorphic`, `changeElementType`, and `updateTypeWithVolatility`.
- Layout/ABI helpers include `getBoxRank`, `applyPathToType`, `hasAbstractResult`, `fromRealTypeID`, `getTypeCode`, `getTypeAsString`, and size/alignment query APIs using `mlir::DataLayout` and `fir::KindMapping`.

## Control Flow
The header is mostly declarations plus simple inline type-case logic. Control flow is expressed as chains of `mlir::isa`, `dyn_cast`, and unwrap loops. More complex behavior, such as record layout inspection, descriptor classification, type parsing/printing, and target-dependent size/alignment computation, is declared here and implemented in corresponding FIR type implementation sources.

## Dependencies
It includes MLIR builtin attributes/types, MLIR data layout interfaces, LLVM `SmallVector`, and LLVM IR type IDs. It forward-declares `FIROpsDialect`, `KindMapping`, `RecordTypeStorage`, MLIR parser/printer/value classes, and LLVM utility classes. It depends on generated FIR type classes from `FIROpsTypes.h.inc` and therefore on `FIRTypes.td` TableGen output.

## Integration Points
This header is used across FIR op verifiers, builders, lowering code, transformation passes, alias analysis, code generation, and runtime ABI lowering. The helper predicates are the common vocabulary for deciding whether a value is a descriptor, array, polymorphic entity, boxed derived type, pass-by-reference argument, character result, or assumed-type entity. The size/alignment APIs integrate FIR types with MLIR data layout and Flang kind mapping.

## Risks
Because many passes depend on these helpers for semantic classification, subtle predicate changes can alter legality, aliasing, lowering, and ABI behavior. Name-based detection of builtin C pointer/devptr records is fragile if naming conventions change. `updateTypeForUnlimitedPolymorphic` intentionally erases intrinsic element types to `none`, so callers must not use it where the original static element type is still required. Target-dependent size/alignment APIs must stay consistent with `KindMapping` and data layout or generated LLVM IR can be wrong.

## Test/Build Signals
Build signals include successful compilation of all FIR/Flang code including generated type declarations. Test signals include FIR type parser/printer tests, verifier tests for illegal nested indirections and shape/rank constraints, lowering tests for character, array, pointer, allocatable, polymorphic, assumed-type, and derived-type cases, plus data-layout-sensitive codegen tests that exercise `KindMapping` and size/alignment queries.
