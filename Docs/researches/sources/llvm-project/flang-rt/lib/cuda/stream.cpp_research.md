# Research: sources/llvm-project/flang-rt/lib/cuda/stream.cpp

## Purpose

`stream.cpp` implements basic CUDA stream state helpers for the Flang CUDA runtime.

## Important APIs/Data Structures

`CUFSetDefaultStream`, `CUFGetDefaultStream`, `CUFStreamSynchronize`, `CUFStreamSynchronizeNull`, and `CUFStreamDestroy` are exported.

## Control Flow

A thread-local `defaultStream` stores the current default stream. Synchronization calls `cudaStreamSynchronize()` on either an explicit stream or the thread-local default. Destroy resets tracked allocation stream associations before calling `cudaStreamDestroy()`.

## Dependencies

It depends on CUDA stream/allocator/common headers, allocator registry and environment headers, lock/stat/terminator support, and CUDA stream APIs.

## Integration Points

CUDA allocation and launch code can use these helpers to coordinate stream selection and cleanup; allocator tracking uses `CUFResetStream` before stream destruction.

## Risks

The default stream is thread-local, so cross-thread expectations can diverge. Destroying a stream with outstanding async allocations depends on reset/free behavior being correct. CUDA error codes are returned directly as `int` rather than translated to `Stat` values.

## Test/Build Signals

Build signals are CUDA runtime linkage. Tests should cover per-thread default streams, null/default synchronization, explicit stream synchronization, destroy cleanup of tracked allocations, and CUDA error propagation.
