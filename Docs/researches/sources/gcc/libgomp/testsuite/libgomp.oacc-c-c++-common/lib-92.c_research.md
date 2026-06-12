# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/lib-92.c

## Purpose
Exercises a focused slice of the OpenACC runtime library API and checks that libgomp accepts valid state transitions or reports the expected failure. The case is specifically about OpenACC and CUDA interoperation rather than ordinary OpenACC compute execution.

## Important APIs and Data Structures
OpenACC runtime calls `acc_get_device_num`, `acc_set_device_num`, `acc_get_current_cuda_context`, `acc_copyout`, `acc_init`, `acc_copyin`, `acc_get_cuda_stream`, `acc_is_present`; threading calls `pthread_attr_init`, `pthread_create`, `pthread_attr_destroy`, `pthread_join`.

## Control Flow
The file defines helper routines `test`, and `main` drives the end-to-end test sequence. After initializing the NVIDIA device, the test sets up CUDA modules, streams, and mapped buffers, launches one or more driver-level kernels, synchronizes through OpenACC async operations, and validates timing or stream state. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<errno.h>`, `<ctype.h>`, `<openacc.h>`. Threaded cases rely on POSIX threads and on libgomp maintaining correct per-thread OpenACC state.

## Integration Points
These cases specifically bind libgomp OpenACC async queues and device selection to CUDA driver objects such as `CUstream`, `CUmodule`, and `CUfunction`. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
Timing thresholds, stream ordering, and driver-level module loading make these cases sensitive to backend latency changes, unavailable CUDA features, or altered async semantics.

## Test/Build Signals
The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract.
