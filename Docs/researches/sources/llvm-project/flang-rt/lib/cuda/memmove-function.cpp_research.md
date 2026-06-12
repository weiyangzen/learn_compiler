# Research: sources/llvm-project/flang-rt/lib/cuda/memmove-function.cpp

## Purpose

`memmove-function.cpp` defines CUDA copy callbacks matching the runtime `MemcpyFct`/`MemmoveFct` signatures.

## Important APIs/Data Structures

`MemmoveHostToDevice`, `MemmoveDeviceToHost`, `MemmoveDeviceToDevice`, `MemcpyHostToDevice`, `MemcpyDeviceToHost`, and `MemcpyDeviceToDevice` are the exported C++ helpers.

## Control Flow

Each helper calls synchronous `cudaMemcpy` with the matching direction and returns the destination pointer. Comments note future async stream support.

## Dependencies

It depends on CUDA memmove/common headers, `Terminator`, and `cuda_runtime.h`.

## Integration Points

CUDA allocation, pointer, memory-transfer, and assignment paths pass these functions into generic runtime assignment/initialization code to move descriptor payloads between host and device memory spaces.

## Risks

All copies are synchronous and stream-unaware. Despite the names, `memmove` overlap semantics are delegated to CUDA copy behavior. Direction mismatches can corrupt data or fail at runtime.

## Test/Build Signals

Build signals are CUDA runtime linkage. Tests should exercise host-device, device-host, and device-device assignment paths and verify data movement and CUDA error reporting.
