# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRTypes.td

## Purpose
This TableGen file declares FIR dialect type definitions and reusable type constraints. It is the schema source for generated C++ type classes included by `FIRType.h`, and it defines the textual mnemonics, parameters, builders, verifiers, and assembly formats for FIR's Fortran-aware type system.

## Important APIs/Data Structures
- Type definition base: `FIR_Type` wraps MLIR `TypeDef` for `FIROpsDialect` and assigns type mnemonics.
- Descriptor and procedure types: `fir.boxchar`, `fir.boxproc`, `fir.box`, and `fir.class`; `fir.box` and `fir.class` share the C++ base `BaseBoxType` and carry an element type plus volatility.
- Intrinsic and marker types: `fir.char`, `fir.int`, `fir.unsigned`, `fir.logical`, `fir.field`, `fir.len`, `fir.void`, and `fir.dscope`.
- Reference-like types: `fir.heap`, `fir.ptr`, `fir.ref`, and `fir.llvm_ptr`; heap/pointer/reference types carry element types and verifier constraints around indirection composition.
- Aggregate/layout types: `fir.type`/`RecordType`, `fir.array`/`SequenceType`, `fir.vector`, `fir.shape`, `fir.shapeshift`, `fir.shift`, `fir.slice`, and `fir.tdesc`.
- `RecordType` exposes fields and length parameters, finalization, packing, sequence flags, and storage identity. `SequenceType` exposes shape, rank, dynamic/unknown extent checks, constant array size, and element access.
- Type constraints include `AnyIntegerType`, `AnyLogicalType`, `AnyReferenceLike`, `AnyBoxLike`, `AnyRefOrBoxType`, `AnyShapeType`, `AnyShapeOrShiftType`, `AnyCoordinateType`, `AnyAddressableLike`, `ArrayOrBoxOrRecord`, and `AnyBoxedArray`.

## Control Flow
The file is declarative. TableGen emits parse/print, builders, verifiers, storage plumbing, and C++ accessors according to each type definition. Custom assembly and verifier declarations are used where type syntax or invariants cannot be represented by simple generated forms, such as boxes, records, references, sequences, vectors, and type descriptors.

## Dependencies
It includes `mlir/IR/AttrTypeBase.td` and `flang/Optimizer/Dialect/FIRDialect.td`. Type constraints reference MLIR builtin predicates, FIR C++ predicates such as `fir::isa_fir_or_std_type`, `fir::isa_complex`, and `fir::getBoxRank`, and helper invariants such as `singleIndirectionLevel` from `FIRType.h` in debug builds.

## Integration Points
Generated classes are consumed by `FIRType.h`, FIR operation definitions, operation verifiers, lowering, descriptor handling, parser/printer tests, and conversions. `FIROps.td` imports this file and uses its constraints extensively for operand and result typing. The constraints are also part of the contract for other dialects, including MIF, that use FIR types directly.

## Risks
Type mnemonics and custom assembly are part of the stable textual FIR format; changes require synchronized parser/printer and test updates. Incorrect type constraints can either reject valid Fortran IR or allow illegal IR that later lowering cannot handle. Pointer/heap/reference nesting rules are semantically important because FIR distinguishes Fortran pointer, allocatable, reference, and low-level LLVM pointer forms. Record finalization and sequence shape behavior affect layout, descriptors, ABI, and code generation.

## Test/Build Signals
The immediate build signal is successful MLIR TableGen generation of `FIROpsTypes.h.inc` and related definitions, followed by C++ compilation of FIR type implementations. Behavioral signals include type parser/printer lit tests, verifier diagnostics for invalid types, lowering tests using characters, arrays, records, pointers, allocatables, polymorphism, assumed-rank/assumed-shape descriptors, and downstream conversion/codegen tests that confirm the generated type APIs match implementation expectations.
