# Research: sources/llvm-project/flang/include/flang/Lower/CUDA.h

## Purpose
This header declares CUDA Fortran lowering utilities for allocator selection, CUF data attributes, device component addressing, transfer conversion recognition, and double-descriptor detection.

## Important APIs/Data Structures
`getAllocatorIdx(sym)` maps semantic CUDA data attributes to runtime allocator registry positions. Other APIs include `gatherDeviceComponentCoordinatesAndType`, `translateSymbolCUFDataAttribute`, `isTransferWithConversion`, and `hasDoubleDescriptor`.

## Control Flow
`getAllocatorIdx()` inspects the ultimate semantic symbol for CUDA data attributes and returns pinned, device, managed, unified, or default allocator IDs. Other functions support lowering by producing coordinate lists, CUF attributes, recognizing transfer conversions, and detecting descriptor shapes.

## Dependencies
The header depends on FIR builder/mutable box utilities, CUF dialect operations, runtime allocator constants, semantic tools, MLIR func/OpenACC dialects, and HLFIR elemental operations.

## Integration Points
Allocatable lowering uses allocator IDs. Variable/type/expression lowering uses CUF data attributes and component coordinate gathering for device data. HLFIR/FIR conversion paths can use transfer conversion and double descriptor checks.

## Risks
CUDA attribute interpretation must match semantic analysis and runtime allocator registry positions. Device component coordinates combine semantic record layout and FIR record types, so type drift can break generated access paths.

## Test/Build Signals
CUDA Fortran lowering tests should cover pinned/device/managed/unified allocation, CUF attribute emission, device component access, transfer with conversion, and allocatable double-descriptor cases.
