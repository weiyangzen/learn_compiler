# Research: sources/llvm-project/flang-rt/lib/cuda/init.cpp

## Purpose

`init.cpp` provides CUDA runtime initialization for Flang CUDA Fortran support.

## Important APIs/Data Structures

The single exported entry is `CUFInit()`.

## Control Flow

`CUFInit()` checks `executionEnvironment.cudaStackLimit`; when nonzero it calls `cudaDeviceSetLimit(cudaLimitStackSize, value)` and reports CUDA errors through the runtime macro.

## Dependencies

It depends on CUDA init/common headers, runtime environment settings, `Terminator`, and `cuda_runtime.h`.

## Integration Points

Lowered programs or runtime startup call this entry before CUDA kernels need configured device stack limits.

## Risks

Only stack-limit initialization is performed here. CUDA context creation and error behavior depend on the CUDA runtime and the environment settings parsed elsewhere.

## Test/Build Signals

Build signals are CUDA linkage. Runtime tests can set the stack-limit environment field and observe successful `cudaDeviceSetLimit` or reported CUDA errors.
