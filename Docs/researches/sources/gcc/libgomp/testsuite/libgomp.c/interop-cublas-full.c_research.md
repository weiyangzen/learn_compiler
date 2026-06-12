# Research: sources/gcc/libgomp/testsuite/libgomp.c/interop-cublas-full.c

## Purpose

Validates OpenMP interop object creation and foreign-runtime handle exposure for accelerator back ends such as CUDA, HIP, HSA, cuBLAS, or hipBLAS. The file probes vendor/framework identifiers plus device, context, stream, or library handles and then sanity-checks them with backend API calls or fallback declarations.

## Important APIs/Data Structures
- Top-level state: static int used_variant = 0;
- Primary OpenMP constructs: `declare`, `simd`, `target`, `dispatch`
- OpenMP APIs used: `omp_interop_t`, `omp_interop_rc_t`, `omp_intptr_t`, `omp_get_interop_int`, `omp_ipr_fr_id`, `omp_irc_success`, `omp_ifr_cuda`, `omp_get_interop_ptr`, `omp_ipr_targetsync`, `omp_initial_device`
- Backend/runtime symbols: `cudablas`, `cuBlas`, `cuda`, `cudaTypedefs`, `cuda_runtime`, `cublas_v2`, `cublasStatus_t`, `cudaStream_t`, `cublasContext`, `cublasHandle_t`
- Local compile-time constants/macros: `#define cublasCreate cublasCreate_v2`, `#define cublasSetStream cublasSetStream_v2`, `#define cublasDaxpy cublasDaxpy_v2`

## Control Flow
- `main` orchestrates the test by calling: `run_test`.
- Helper routines or outlined test kernels: `__has_include`, `run_cuBlasdaxpy`, `arch`, `run_daxpy`, `run_test`.
- The execution path is pragma-driven: 4 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<assert.h>`, `<omp.h>`, `"../libgomp.c-c++-common/on_device_arch.h"`, `<cuda.h>`, `<cudaTypedefs.h>`, `<cuda_runtime.h>`, `<cublas_v2.h>`, `"../../../include/cuda/cuda.h"`
- Testsuite gating/options: `/* { dg-require-effective-target openacc_cublas } */`; `/* { dg-additional-options "-lcublas" } */`
- Foreign accelerator runtime APIs are part of the dependency surface, so the test also checks ABI compatibility between OpenMP interop handles and backend library expectations.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.
- Interop objects are used as opaque handles handed off from libgomp to a foreign accelerator runtime; the file verifies that the integer and pointer properties are stable enough for downstream library calls.

## Risks
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Runtime checks use `assert`, which means the intended signal is a precise API/property mismatch rather than silent numerical drift.
