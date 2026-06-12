# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Support/RegisterOpenACCExtensions.cpp

## Purpose
This file registers FIR, HLFIR, CUF, and OpenACC dialect extensions needed for FIR-aware OpenACC lowering. It attaches OpenACC mapping, pointer-like, reduction, partial-entity, global-access, outlining, and operation-move interfaces to concrete dialect types and operations.

## Important APIs and Data Structures
- `fir::acc::registerOpenACCExtensions(mlir::DialectRegistry &)` is the sole exported entry point.
- Interface models attached here include `OpenACCMappableModel`, `OpenACCPointerLikeModel`, `OpenACCReducibleLogicalModel`, `PartialEntityAccessModel`, `AddressOfGlobalModel`, `GlobalVariableModel`, `IndirectGlobalAccessModel`, `OutlineRematerializationModel`, `OffloadRegionModel`, `OperationMoveModel`, and `ReductionInitOpFortranObjectViewModel`.
- `registerAttrsExtensions(registry)` is invoked to register attribute-level extension support.

## Control Flow
The function adds multiple dialect-registry extensions. For FIR, it attaches type interfaces to box, class, reference, pointer, heap, LLVM pointer, and logical types, then attaches operation interfaces to coordinate/declare/global/indirect-access/rematerializable operations. Separate extensions attach HLFIR partial-entity interfaces, CUF kernel offload-region support, and FIR-aware interfaces to OpenACC compute and reduction operations.

## Dependencies
The file depends on FIR, CUF, HLFIR, and OpenACC dialect definitions plus FIR OpenACC operation/type interface model headers. It does not perform transformation itself; it prepares the MLIR context so other utilities and passes can query interface behavior.

## Integration Points
This registration must happen before OpenACC lowering or transformations that call `dyn_cast<acc::MappableType>`, `PointerLikeType`, offload-region interfaces, partial-entity access interfaces, or recipe-generation hooks. `FIROpenACCUtils.cpp` and OpenACC transform passes depend on these interfaces being attached.

## Risks
If a FIR type or operation needed by OpenACC is omitted, later passes may fail assertions, miss mappings, or generate incomplete recipes. Interface attachment is context-global and order-sensitive: consumers must ensure this registration is included in dialect setup. Adding new FIR/HLFIR/CUF operations for OpenACC usually requires updating this registration.

## Test and Build Signals
Build coverage comes from the OpenACC support library. Runtime signals are MLIR/Flang tests that exercise OpenACC mappings for FIR boxes, pointers, reductions, partial entities, globals, CUF kernels, and outlined compute regions; missing registration usually appears as failed casts, verifier failures, or unhandled interface queries.
