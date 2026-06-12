# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FIRType.cpp

## Purpose
`FIRType.cpp` implements FIR dialect type parsing, printing, verification, storage, and type utility routines. It is the central runtime for FIR type semantics used by the optimizer, including record types, boxes/classes, references, sequences, character/logical/integer kinds, vector types, and conversion to ISO C descriptor type codes.

## Important APIs and Data Structures
- `fir::parseFirType` and `fir::printFirType` bridge FIR dialect type assembly syntax to generated TableGen parsers/printers.
- `detail::RecordTypeStorage` is the custom MLIR type storage for `fir::RecordType`, holding the record name, finalization state, LEN parameter list, component type list, packed flag, and sequence flag.
- Type predicates and unwrap helpers include `isa_fir_type`, `isa_fir_or_std_type`, `dyn_cast_ptrEleTy`, `dyn_cast_ptrOrBoxEleTy`, `unwrapAllRefAndSeqType`, `getFortranElementType`, `extractSequenceType`, `getBoxRank`, and descriptor/polymorphism predicates.
- Mutators and type transformers include `updateTypeWithVolatility`, `changeElementType`, and `BaseBoxType::getBoxTypeWithNewAttr`.
- Descriptor-facing helpers include `getTypeCode`, `getTypeAsString`, `BaseBoxType::getBaseAddressType`, `unwrapInnerType`, and `getElementOrSequenceType`.
- Generated type classes are included through `FIROpsTypes.cpp.inc`, while hand-written methods specialize parsing, printing, verification, and type-specific helpers.

## Control Flow
Parsing generally enters through `parseFirType`, then dispatches to generated parsers or hand-written static parse functions for singleton, type, record, sequence, box, class, vector, and related types. Verification is split between generic helpers such as `verifyRecordMemberType` and type-specific `verify` methods. Record parsing/finalization checks that a named record is not redefined inconsistently, validates LEN parameters as integral, rejects invalid field types, and rejects duplicate member names.

Type analysis is mostly implemented as recursive or `TypeSwitch`-based descent through wrapper types. For example, derived-type lookup unwraps pointers, heaps, sequences, and boxes; dynamic-size checks recurse through sequence extents, dynamic character lengths, and nested records; descriptor and polymorphic predicates unwrap references before class/box checks. Box helpers normalize heap/pointer/ref wrappers so downstream passes can reason about base address, element type, and sequence rank.

## Dependencies
This file depends on FIR dialect headers, kind mapping support, ISO Fortran binding constants, pointer model support, MLIR parser/printer/diagnostics/type infrastructure, and LLVM ADT utilities. It relies heavily on generated TableGen type definitions from `FIROpsTypes.cpp.inc`.

## Integration Points
These type APIs are used by FIR/HLFIR operation verifiers, lowering, runtime descriptor construction, alias/effect reasoning, and passes that need Fortran semantic classification. `KindMapping` is required when translating FIR logical, character, real, and complex types into CFI type codes or stable type-name strings. Volatility propagation is consumed by declare-like operations and memory effect modeling.

## Risks
- Several unsupported-type paths use `llvm_unreachable` or fatal errors, so unexpected MLIR types can crash rather than emit recoverable diagnostics.
- Record storage is mutable until finalization; inconsistent finalization or parse order bugs could produce surprising shared type state.
- Recursive record utilities assume recursive structure is mediated by pointer-like wrappers; malformed types could create recursion hazards if invariants are broken.
- `getRealBitsize` creates a temporary `LLVMContext` and carries a FIXME, which is a signal that behavior may not be ideal for all targets.
- Volatility and box attribute transformations must preserve nested pointer/allocatable semantics exactly or later memory effects and lowering can be wrong.

## Test/Build Signals
Build coverage comes from the FIR dialect library that compiles this file with generated `FIROpsTypes.cpp.inc`. Useful tests are MLIR parsing/printing round trips for every FIR type, verifier-negative tests for invalid record fields and wrapper element types, and lowering tests that exercise descriptors, polymorphic/unlimited polymorphic types, dynamic characters, volatile boxes/references, and ISO C descriptor type-code generation.
