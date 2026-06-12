# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CUF/Attributes/CUFAttr.cpp

## Purpose
This file registers and provides helper queries for CUDA Fortran attributes in the CUF dialect. It covers data attributes, procedure attributes, launch bounds, cluster dimensions, and data transfer kinds via generated attribute classes.

## Important APIs/Data Structures
`CUFDialect::registerAttributes` registers `ClusterDimsAttr`, `DataAttributeAttr`, `DataTransferKindAttr`, `LaunchBoundsAttr`, and `ProcAttributeAttr`. Helper functions include `getDataAttr`, `hasDataAttr`, `isDeviceDataAttribute`, and `hasDeviceDataAttr`.

## Control Flow
`getDataAttr` first checks for the prefixed CUF data attribute name, then for the unprefixed declaration spelling. `hasDataAttr` compares a found attribute with an expected enum value. `isDeviceDataAttribute` classifies device-like data locations, and `hasDeviceDataAttr` applies that classification to an operation.

## Dependencies
The file depends on CUF attribute and dialect headers, MLIR builder/type/dialect implementation APIs, operation definitions, and generated enum/attribute implementation includes.

## Integration Points
FIR, HLFIR, CUF operations, and codegen passes can use these helpers to identify device, managed, constant, shared, unified, and other CUDA Fortran data attributes. The attributes are registered during CUF dialect initialization.

## Risks
Dual lookup of prefixed and unprefixed names is necessary for declaration forms; removing either path would break existing IR. Device classification must stay aligned with semantic expectations in allocation, mapping, and offload passes.

## Test/Build Signals
Tests should parse and print each generated CUF attribute and verify helper behavior on operations with prefixed and unprefixed data attributes. Build signals include successful generation of `CUFEnumAttr.cpp.inc` and `CUFAttr.cpp.inc`.
