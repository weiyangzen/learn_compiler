# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUDAKernelOpInterface.td

## Purpose

`CUDAKernelOpInterface.td` defines a marker operation interface for lowered IR operations that semantically represent CUDA kernel boundaries.

## Important APIs and Data Structures

It defines `CUDAKernelOpInterface : OpInterface<"CUDAKernelOpInterface">` in C++ namespace `::fir`. The interface has a descriptive contract but no custom methods.

## Control Flow

MLIR TableGen consumes this definition to generate interface declarations and definitions. At runtime, transformations query whether an operation implements the interface.

## Dependencies

It includes `mlir/IR/OpBase.td` and is referenced by dialect operation definitions such as CUF ops.

## Integration Points

The interface is deliberately placed in the FIR dialect layer so FIR-level transformations can detect CUF kernel boundaries without depending on the CUF dialect, avoiding circular library dependencies in shared builds.

## Risks

Because the interface is a marker, semantic behavior is enforced by consumers rather than methods. Missing implementation on a kernel-like op would allow transformations to move or fold values across a boundary incorrectly.

## Test/Build Signals

Build signals include generated interface headers and definitions via `CUDAKernelOpInterfaceIncGen`. Test signals include TableGen compilation and transformation tests that treat `cuf.kernel` as an opaque kernel region.
