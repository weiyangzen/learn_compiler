# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUDAKernelOpInterface.h

## Purpose

`CUDAKernelOpInterface.h` exposes the generated C++ declaration for a FIR-owned marker interface identifying operations that act as CUDA kernel boundaries.

## Important APIs and Data Structures

The file includes MLIR operation definition support and `CUDAKernelOpInterface.h.inc`, which is generated from the TableGen interface definition.

## Control Flow

There is no executable control flow. Operations that implement the generated interface can be queried by transformations to recognize CUDA kernel boundaries.

## Dependencies

It depends on MLIR `OpDefinition.h` and the generated include produced from `CUDAKernelOpInterface.td`.

## Integration Points

CUF operations include this header so `cuf.kernel` can implement the interface without introducing a reverse dependency from FIR transforms to the CUF dialect.

## Risks

The generated include must be built before clients compile. The interface intentionally has no methods, so transformations must treat its presence as a semantic marker only.

## Test/Build Signals

Build signals include successful generation of `CUDAKernelOpInterface.h.inc` and compilation of CUF ops that implement it. Test signals include FIR transformations detecting kernel-boundary ops by interface.
