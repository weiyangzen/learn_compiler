# Research: sources/llvm-project/flang/lib/Optimizer/Builder/CUFCommon.cpp

## Purpose

This file provides shared CUDA Fortran builder utilities used by passes and lowering code. It handles GPU module creation, CUDA device-context detection, registered device global classification, pointer descriptor synchronization, element byte-size computation, and array element-count computation.

## Important APIs/Data Structures

- `cuf::getOrCreateGPUModule` retrieves or inserts the CUDA device `gpu.module`.
- `cuf::isCUDADeviceContext(Operation *)` and `cuf::isCUDADeviceContext(Region &, bool)` determine whether an operation/region is inside CUDA device execution.
- `cuf::isRegisteredDeviceAttr` recognizes `Device`, `Managed`, and `Constant` data attributes.
- `cuf::isRegisteredDeviceGlobal` checks mutable device-registered FIR globals.
- `cuf::genPointerSync` emits `cuf.sync_descriptor` for registered device globals behind HLFIR declares.
- `cuf::computeElementByteSize` maps FIR/MLIR scalar or sequence element types to byte sizes.
- `cuf::computeElementCount` computes dynamic element counts from FIR shape operations or static sequence type sizes.

## Control Flow

GPU module creation first looks up the well-known CUDA device module symbol, marks the parent module as a GPU container, creates a `gpu.module` when missing, and inserts it through the provided symbol table. Device-context checks climb parent regions for CUF kernels, OpenACC compute/host-data regions, CUDA procedure attributes on `func.func`, and optionally FIR `do concurrent` loop offload. Pointer sync peels `hlfir.declare` to `fir.address_of`, looks up the corresponding `fir.global`, and emits synchronization only for registered device globals. Element-size and element-count helpers use type switches and shape-op pattern recognition.

## Dependencies

The file depends on CUF builder declarations, FIR builder utilities, CUF operations and attributes, FIR kind mapping, HLFIR operations, MLIR GPU, func, NVVM, OpenACC dialects, FIR global operations, and MLIR arithmetic constants.

## Integration Points

These utilities are shared by CUDA Fortran lowering and optimization passes. GPU module creation supports device function/module emission. Context checks guide whether code should be generated for host or device. Pointer sync integrates HLFIR declarations and CUF descriptor synchronization. Element size/count helpers support data movement and memory-copy lowering.

## Risks

Device-context classification is semantic policy; misclassifying host-device procedures, OpenACC regions, or do-concurrent offload can send code down the wrong lowering path. `genPointerSync` recognizes only a specific `hlfir.declare` to `fir.address_of` to `fir.global` pattern. `computeElementByteSize` returns zero or emits an error for unsupported types, so callers must handle failure. `computeElementCount` only recognizes `fir.shape` and `fir.shape_shift` dynamic shapes or static `fir.sequence` sizes.

## Test/Build Signals

Tests should cover GPU module insertion, CUDA procedure attributes, OpenACC and CUF kernel context detection, do-concurrent offload flag behavior, descriptor sync for registered device globals, element size for integer/real/logical/complex/character arrays, and element count for dynamic and static shapes. Build coverage is through `FIRBuilder` and CUDA Fortran lowering tests.
