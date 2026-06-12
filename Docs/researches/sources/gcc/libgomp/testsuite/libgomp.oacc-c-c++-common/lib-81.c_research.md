# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/lib-81.c

## Purpose
Exercises a focused slice of the OpenACC runtime library API and checks that libgomp accepts valid state transitions or reports the expected failure. The case is specifically about OpenACC and CUDA interoperation rather than ordinary OpenACC compute execution.

## Important APIs and Data Structures
OpenACC runtime calls `acc_init`, `acc_get_device_num`, `acc_malloc`, `acc_map_data`, `acc_get_cuda_stream`, `acc_set_cuda_stream`, `acc_wait_all_async`, `acc_async_test`, `acc_wait`, `acc_unmap_data`, `acc_free`, `acc_shutdown`; CUDA driver calls `cuDeviceGet`, `cuDeviceGetAttribute`, `cuModuleLoad`, `cuModuleGetFunction`, `cuStreamCreate`, `cuLaunchKernel`.

## Control Flow
The file defines helper routines `fprintf`, `i`, `cuLaunchKernel`, and `main` drives the end-to-end test sequence. After initializing the NVIDIA device, the test sets up CUDA modules, streams, and mapped buffers, launches one or more driver-level kernels, synchronizes through OpenACC async operations, and validates timing or stream state. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<openacc.h>`, `<cuda.h>`, `"timer.h"`. Timing-sensitive CUDA cases also depend on local `timer.h` helpers for elapsed-time measurement. CUDA interop tests depend on the external PTX module `subr.ptx` and named kernels loaded from it at runtime.

## Integration Points
These cases specifically bind libgomp OpenACC async queues and device selection to CUDA driver objects such as `CUstream`, `CUmodule`, and `CUfunction`. NVIDIA-only `dg` guards show that this behavior is expected only when the CUDA offload plugin is active.

## Risks
Timing thresholds, stream ordering, and driver-level module loading make these cases sensitive to backend latency changes, unavailable CUDA features, or altered async semantics.

## Test/Build Signals
Execution mode directives: `run { target openacc_nvidia_accel_selected }`. Extra compile/offload options: `-lcuda`. Required effective targets: `openacc_cuda`.
