# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/Attributes/CUFAttr.td

## Purpose

`CUFAttr.td` defines MLIR TableGen attributes and enums for the CUDA Fortran dialect.

## Important APIs and Data Structures

It defines `cuf_DataAttribute`, `cuf_DataAttributeAttr`, `cuf_ProcAttribute`, `cuf_ProcAttributeAttr`, `cuf_LaunchBoundsAttr`, `cuf_ClusterDimsAttr`, `cuf_DataTransferKind`, and `cuf_DataTransferKindAttr`. Enums cover CUDA data attributes, procedure attributes, and transfer direction.

## Control Flow

TableGen consumes the definitions to generate enum and attribute classes, parsers, printers, and assembly formats. Runtime code constructs and reads the generated attributes.

## Dependencies

It includes `CUFDialect.td` and MLIR `EnumAttr.td`. Attribute definitions depend on the CUF dialect being available.

## Integration Points

`CUFAttr.h` includes generated outputs from this file. CUF operations in `CUFOps.td` use these attributes for allocation classes, procedure attributes, transfer kinds, launch bounds, and cluster dimensions.

## Risks

Enum numeric values are part of serialized IR stability. Assembly mnemonic changes affect textual IR tests and compatibility. Texture is omitted because it is obsolete and rejected by semantics, so frontend behavior must remain aligned.

## Test/Build Signals

Build signals include successful generation of enum and attr includes. Test signals include textual MLIR parse/print round trips for CUF attributes and CUDA Fortran lowering tests that produce each attribute form.
