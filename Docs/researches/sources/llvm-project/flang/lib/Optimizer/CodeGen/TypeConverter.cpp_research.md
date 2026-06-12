# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/TypeConverter.cpp

## Purpose
This file defines `fir::LLVMTypeConverter`, the FIR-specific extension of MLIR's LLVM type converter. It maps FIR types to LLVM dialect types and owns TBAA attachment support for lowered memory operations.

## Important APIs/Data Structures
The constructor registers conversions for `fir.box`, `fir.class`, `fir.char`, `fir.heap`, `fir.ptr`, `fir.ref`, `fir.type`, `fir.array`, `fir.tdesc`, `fir.vector`, tuples, `NoneType`, and dummy scope types. Important methods include `convertRecordType`, `requiresExtendedDesc`, `convertBoxTypeAsStruct`, `convertBoxType`, `convertBoxProcType`, `convertCharType`, `convertSequenceType`, `convertTypeDescType`, `offsetType`, `indexType`, and `attachTBAATag`.

## Control Flow
Construction derives LLVM lowering options from module data layout, creates target specifics and a `TBAABuilder`, then installs type conversion lambdas. Record conversion creates identified LLVM structs and uses a recursion stack to handle recursive types. Box conversion can build a full descriptor struct layout, including base address, element length, version, rank, type, attribute, extra, dimensions, and optional extended descriptor fields.

## Dependencies
The file depends on FIR descriptor models, TBAA builder, target ABI specifics, FIR type/kind/context support, internal name utilities, Fortran runtime descriptor constants, and MLIR LLVM conversion support.

## Integration Points
Lowering patterns use this converter to legalize FIR types before LLVM conversion. `Target.cpp` provides boxchar memory types. `TBAABuilder` receives alias-tag requests through `attachTBAATag`.

## Risks
Descriptor layout must match `ISO_Fortran_binding.h` and Flang runtime descriptor addenda. `convertBoxType` currently lowers boxes to opaque LLVM pointers, while `convertBoxTypeAsStruct` is used when a struct view is required. Derived types with length parameters in extended descriptors are TODO. Recursive type handling must avoid incomplete or conflicting struct bodies.

## Test/Build Signals
Tests should cover records, recursive records, descriptors of different ranks, polymorphic and unlimited polymorphic boxes, dynamic-length characters, arrays with constant and dynamic extents, tuple conversion, and 32-bit pointer data-layout index width.
