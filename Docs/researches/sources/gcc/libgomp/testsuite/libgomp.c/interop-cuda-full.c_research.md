# Research: sources/gcc/libgomp/testsuite/libgomp.c/interop-cuda-full.c

## Purpose

Validates OpenMP interop object creation and foreign-runtime handle exposure for accelerator back ends such as CUDA, HIP, HSA, cuBLAS, or hipBLAS. The file probes vendor/framework identifiers plus device, context, stream, or library handles and then sanity-checks them with backend API calls or fallback declarations.

## Important APIs/Data Structures
- Primary OpenMP constructs: `interop`
- OpenMP APIs used: `omp_interop_rc_t`, `omp_interop_t`, `omp_interop_none`, `omp_interop_fr_t`, `omp_get_interop_int`, `omp_ipr_fr_id`, `omp_irc_success`, `omp_ifr_cuda`, `omp_ifr_cuda_driver`, `omp_ipr_vendor`
- Backend/runtime symbols: `cuda`, `cudaTypedefs`, `cuda_runtime`, `cudaError_t`, `cudaStream_t`, `cudaSuccess`, `cudaDeviceAttr`, `cudaDevAttrClockRate`, `cudaDevAttrMaxGridDimX`, `cudaDeviceGetAttribute`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- The execution path is pragma-driven: 1 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<assert.h>`, `<omp.h>`, `<cuda.h>`, `<cudaTypedefs.h>`, `<cuda_runtime.h>`, `"../../../include/cuda/cuda.h"`
- Testsuite gating/options: `/* { dg-require-effective-target openacc_cuda } */`; `/* { dg-require-effective-target openacc_cudart } */`; `/* { dg-additional-options "-lcuda -lcudart" } */`
- Foreign accelerator runtime APIs are part of the dependency surface, so the test also checks ABI compatibility between OpenMP interop handles and backend library expectations.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.
- Interop objects are used as opaque handles handed off from libgomp to a foreign accelerator runtime; the file verifies that the integer and pointer properties are stable enough for downstream library calls.

## Risks
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run { target { offload_device_nvptx } } } */`
- Mode: `/* { dg-do link { target { ! offload_device_nvptx } } } */`
- Runtime checks use `assert`, which means the intended signal is a precise API/property mismatch rather than silent numerical drift.
