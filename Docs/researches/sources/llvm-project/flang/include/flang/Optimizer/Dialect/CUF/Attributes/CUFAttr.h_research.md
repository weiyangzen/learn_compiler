# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/Attributes/CUFAttr.h

## Purpose

`CUFAttr.h` exposes CUDA Fortran dialect attributes and helper functions for mapping frontend CUDA metadata to MLIR CUF attributes.

## Important APIs and Data Structures

The header includes generated enum and attribute classes. It defines attribute-name constants for data, procedure, launch bounds, and cluster dimensions. Inline helpers `getDataAttribute` and `getProcAttribute` map `Fortran::common::CUDADataAttr` and `CUDASubprogramAttrs` to `cuf::DataAttributeAttr` and `cuf::ProcAttributeAttr`. It declares `getDataAttr`, `hasDataAttr`, `isDeviceDataAttribute`, and `hasDeviceDataAttr`.

## Control Flow

Mapping helpers switch on optional frontend enum values and return empty attributes for absent, obsolete, or extension-only cases. Query helpers are declared for implementation elsewhere.

## Dependencies

Dependencies include Fortran support enums, MLIR builtin attributes, MLIR operations, LLVM string references, and generated CUF attr includes.

## Integration Points

Lowering uses these helpers when annotating FIR/CUF operations with CUDA data and procedure attributes. CUF ops consume these attributes in allocation, deallocation, data transfer, and kernel-related operations.

## Risks

Frontend enum changes must be mirrored here. Some CUDA frontend cases are intentionally omitted or remapped, such as obsolete texture and `UseDevice` mapping to device. Attribute-name consistency matters for parsers and passes.

## Test/Build Signals

Build signals include generated include availability and exhaustive switch compilation. Test signals include CUDA Fortran lowering tests for each data/procedure attribute and verifier tests for device-data classification.
