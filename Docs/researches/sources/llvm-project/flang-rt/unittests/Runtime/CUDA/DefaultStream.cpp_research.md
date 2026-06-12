# Research: sources/llvm-project/flang-rt/unittests/Runtime/CUDA/DefaultStream.cpp

## Purpose
Tests the CUDA runtime default-stream getter and setter used by flang-rt CUF support.

## Important APIs/data structures
Uses CUDA `cudaStream_t`, `cudaStreamCreate`, `cudaGetLastError`, `RTDECL(CUFGetDefaultStream)`, and `RTDECL(CUFSetDefaultStream)`.

## Control flow
Each test checks that the default stream initially returns null, creates a CUDA stream, verifies no CUDA error occurred, sets the runtime default stream, and confirms a subsequent getter returns the same stream.

## Dependencies
Depends on CUDA runtime, GoogleTest, public CUDA allocator and stream headers.

## Integration points
Built into `FlangCufRuntimeTests`; validates global/default stream state used by CUDA allocation and data-transfer entry points.

## Risks
The two tests are similar and depend on default stream state being reset between tests or isolated by process setup. Created streams are not explicitly destroyed in this file.

## Test/build signals
Passes when CUDA stream creation succeeds and runtime default stream storage round-trips the handle.
