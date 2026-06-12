# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/CUFCommon.h

## Purpose
`CUFCommon.h` declares shared CUDA Fortran utility functions and constants used by optimizer builder/transformation code.

## Important APIs/Data Structures
- `cudaDeviceModuleName` names the GPU module used for CUDA device code.
- `cudaSharedMemSuffix` names generated shared-memory globals.
- `getOrCreateGPUModule` retrieves or creates the CUDA GPU module.
- Context/query helpers detect CUDA device regions and registered device globals/attributes.
- `genPointerSync` synchronizes pointer descriptor state.
- `computeElementByteSize` and `computeElementCount` compute storage metrics for device data.

## Control Flow
The header contains declarations only. Implementations are expected to inspect MLIR operations/regions, symbol tables, FIR globals, and CUF data attributes to decide device context and generate helper IR.

## Dependencies
It depends on FIR ops, MLIR GPU dialect, MLIR builtin ops, FIR builder/kind mapping declarations, and CUF data attributes from the FIR dialect includes.

## Integration Points
CUDA Fortran lowering and transformation passes use this utility layer for module management, device-context decisions, shared memory naming, pointer synchronization, and data-size computations.

## Risks
Device-context detection must agree across lowering and optimization passes. Element byte-size computation depends on kind mapping and must report failures consistently. Pointer synchronization must not corrupt descriptors shared between host and device views.

## Test/Build Signals
Tests should cover GPU module creation/reuse, device region detection, registered device globals, pointer sync IR, element byte-size computation for supported kinds, and element counts for shaped arrays.
