# Research: sources/llvm-project/flang-rt/lib/cuda/kernel.cpp

## Purpose

`kernel.cpp` implements CUDA kernel launch entry points, including regular, cluster, and cooperative launches with optional occupancy-derived grid dimensions.

## Important APIs/Data Structures

`CUFLaunchKernel`, `CUFLaunchClusterKernel`, and `CUFLaunchCooperativeKernel` are exported.

## Control Flow

Each function builds CUDA grid/block launch data from integer arguments. If exactly one grid dimension is negative, it uses occupancy and multiprocessor count to infer a block count for that dimension; more than one negative dimension crashes. It then launches through the appropriate CUDA API and optionally checks errors.

## Dependencies

It depends on CUDA kernel/common headers, descriptors indirectly, runtime environment flags, `Terminator`, and CUDA runtime launch/occupancy APIs.

## Integration Points

Lowered CUDA Fortran kernel calls use these stable C ABI entries for stream, shared-memory, cluster, and cooperative launch support.

## Risks

Grid/block products are assigned to CUDA `dim3` fields, so range and sign conversions matter. Occupancy queries can fail silently unless `cudaCheckError` catches the final launch. Cluster launches require CUDA support for `cudaLaunchKernelExC` attributes.

## Test/Build Signals

Build signals are CUDA headers/library support for all launch APIs. Tests should cover explicit dimensions, one inferred dimension, invalid multiple negative dimensions, stream selection, error checking enabled/disabled, cluster attributes, and cooperative launch support.
