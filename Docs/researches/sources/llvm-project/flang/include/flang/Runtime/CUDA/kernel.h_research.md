# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/kernel.h

## Purpose

This header declares CUDA kernel launch entry points used by lowered CUDA Fortran code, including ordinary, cluster, and cooperative launches.

## Important APIs/data structures

- `CUFLaunchKernel` launches a kernel with grid dimensions, block dimensions, optional stream pointer, shared memory size, parameter array, and extra launch options.
- `CUFLaunchClusterKernel` adds cluster dimensions before grid and block dimensions.
- `CUFLaunchCooperativeKernel` launches cooperative kernels with the ordinary grid/block shape.
- Dimension arguments use `intptr_t` to match MLIR index type and reduce generated casts.

## Control flow

Generated code packages kernel symbol, launch dimensions, stream, shared memory, parameters, and extra options, then calls the appropriate runtime launch wrapper. The runtime implementation translates these values into CUDA launch APIs.

## Dependencies

The header includes `flang/Runtime/entry-names.h`, `<cstddef>`, and `<stdint.h>`. It exposes C ABI functions with `RTDEF` decoration.

## Integration points

- Parser CUDA call chevrons and `CUFKernelDoConstruct` can lower to these launch APIs.
- Stream arguments connect with CUDA runtime stream management.
- MLIR lowering relies on the `intptr_t` dimension convention.
- Descriptor synchronization and memory transfer routines may be invoked before or after launches.

## Risks

- Dimension order is long and positional; grid, block, and cluster fields can be miswired.
- `int64_t *stream` uses pointer-passed stream representation, requiring consistent conversion to CUDA stream handles.
- Parameter and extra arrays are raw `void **` values and must match CUDA ABI expectations.
- Cooperative and cluster launches have device capability constraints handled outside this declaration.

## Test/build signals

Tests should lower and launch ordinary, cluster, and cooperative kernels; verify dimension ordering; exercise null and non-null streams; pass shared memory sizes; and validate parameter packing from generated code.
