# Research: sources/llvm-project/flang/lib/Lower/CUDA.cpp

## Purpose

`CUDA.cpp` contains CUDA Fortran-specific lowering helpers used by Flang's lowering layer. It translates semantic CUDA data attributes into CUF dialect attributes, finds device-resident component coordinates inside FIR record types, detects HLFIR transfer patterns involving conversion, and identifies host/device descriptor cases that need special handling.

The file is intentionally small and targeted: it does not lower whole CUDA constructs, but provides reusable utilities for other lowering code that needs CUDA-aware type, attribute, and HLFIR pattern decisions.

## Important APIs/Data Structures

- `Fortran::lower::gatherDeviceComponentCoordinatesAndType(...)` searches a `fir::RecordType` for the component symbol and appends `fir.field_index` coordinate values needed to address it. It returns the discovered component type.
- `Fortran::lower::translateSymbolCUFDataAttribute(...)` maps a semantic `CUDADataAttr` from a symbol's ultimate definition to a `cuf::DataAttributeAttr`.
- `Fortran::lower::isTransferWithConversion(mlir::Value rhs)` recognizes HLFIR elemental patterns representing copy/conversion transfers and returns a pair of `hlfir::ElementalOp` values: the source copy elemental and the conversion elemental.
- `Fortran::lower::hasDoubleDescriptor(mlir::Value addr)` detects an `hlfir.declare` backed by `fir.address_of`, except for pinned CUDA data, as a double-descriptor case.
- Key IR/data structures include `fir::FirOpBuilder`, `fir::RecordType`, `fir::FieldIndexOp`, `hlfir::DeclareOp`, `hlfir::AssociateOp`, `hlfir::ElementalOp`, `hlfir::DesignateOp`, `hlfir::ApplyOp`, `fir::LoadOp`, `fir::ConvertOp`, `hlfir::NoReassocOp`, and CUF attributes.

## Control Flow

`gatherDeviceComponentCoordinatesAndType` first checks whether the requested symbol name is a direct field of the supplied `fir::RecordType`. If found, it creates one `fir::FieldIndexOp`, appends it to `coordinates`, and returns the field type. If not found directly, it scans immediate record-typed components, looking one level down. When a child record contains the field, it appends the parent and child field indices and returns the child field type. If nothing is found, it emits a TODO for complex derived-type hierarchies.

`translateSymbolCUFDataAttribute` gets the CUDA data attribute from semantic analysis with `GetCUDADataAttr(&sym.GetUltimate())` and delegates conversion to `cuf::getDataAttribute`.

`isTransferWithConversion` defines three local recognizers for HLFIR elemental bodies: a copy elemental, a conversion elemental, and a conversion-from-copy elemental. It first handles `hlfir.declare` values whose memref comes from an `hlfir.associate` source elemental. It then handles direct `hlfir.elemental` defining ops, including nested `hlfir.apply` from a prior copy elemental. Unrecognized values return an empty pair.

`hasDoubleDescriptor` checks whether `addr` is defined by `hlfir.declare`, whether the declared memref originates at `fir.address_of`, and whether the declare lacks CUDA `Pinned` data attribute. Pinned data is excluded; other matching cases return true.

## Dependencies

This file includes `flang/Lower/CUDA.h`, `flang/Lower/AbstractConverter.h`, `flang/Optimizer/Builder/Todo.h`, and `flang/Optimizer/HLFIR/HLFIROps.h`.

It depends on FIR builder and type APIs, HLFIR operation classes, CUF dialect attribute utilities, semantic symbol CUDA attribute queries, LLVM helpers such as `llvm::SmallVector` and `llvm::hasSingleElement`, and MLIR casting/operation APIs.

## Integration Points

The utilities are exposed under `Fortran::lower`, so other lowerers can call them while translating CUDA Fortran entities or assignments. `gatherDeviceComponentCoordinatesAndType` integrates semantic symbols with FIR record layout and coordinate generation. `translateSymbolCUFDataAttribute` bridges semantic attributes to CUF dialect attributes placed on IR. `isTransferWithConversion` likely supports CUDA-aware assignment or transfer optimizations where conversions should be separated from element copies. `hasDoubleDescriptor` helps distinguish descriptors created for global declarations from pinned data that does not need the same double-descriptor treatment.

## Risks

`gatherDeviceComponentCoordinatesAndType` only searches the base record and one nested record level. Deeper or more complex inheritance/component hierarchies hit a TODO, so derived-type CUDA data support is incomplete for those cases.

`isTransferWithConversion` is pattern-sensitive. Small HLFIR canonicalization changes, additional operations in elemental bodies, or alternate conversion forms may cause false negatives because it requires single specific operations such as `hlfir.designate`, `fir.load`, `fir.convert`, `hlfir.apply`, and `hlfir.no_reassoc`.

`hasDoubleDescriptor` relies on defining-op shape and a specific `Pinned` exception. Values that are block arguments, transformed through other ops, or declared through different IR forms will not match.

## Test/Build Signals

Build signals include successful compilation against CUF, FIR, and HLFIR operation/attribute APIs through the `FortranLower` target.

Useful behavioral signals would come from CUDA Fortran lowering tests that inspect generated FIR/HLFIR/CUF attributes for device components, pinned data, global declarations, and transfer-with-conversion patterns. Negative tests for unsupported complex derived-type hierarchy cases should expect the TODO path rather than silent mis-lowering.
