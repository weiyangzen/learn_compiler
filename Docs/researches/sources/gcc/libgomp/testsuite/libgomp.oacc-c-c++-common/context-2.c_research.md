# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/context-2.c

## Purpose
These CUDA-only run tests verify that libgomp/OpenACC and cuBLAS share the same CUDA context instead of creating incompatible contexts behind each other's backs.

## Important APIs/Data Structures
Local functions: `saxpy`, `context_check`, `main`, `fabs`. Key OpenACC directives here are `#pragma acc parallel present (h_X[0:N]), copy (h_Y2[0:N]) copyin (alpha)`. Runtime/library entry points referenced directly include `cuda`, `cuda_runtime_api`, `cublas_v2`, `cuCtxGetCurrent`, `acc_get_current_cuda_context`, `cublasStatus_t`, `cudaError_t`, `cublasHandle_t`, `cuBLAS`, `cublasCreate`, and 10 more. Direct includes in this file are `#include <stdio.h>`, `#include <stdlib.h>`, `#include <cuda.h>`, `#include <cuda_runtime_api.h>`, `#include <cublas_v2.h>`, `#include <openacc.h>`.

## Control Flow
The test starts by creating a cuBLAS handle, captures the current CUDA context, points OpenACC at the same device, and then performs a mix of OpenACC copies or kernels and cuBLAS SAXPY calls. `context_check` is called after every major step to compare `cuCtxGetCurrent()` and `acc_get_current_cuda_context()` against the original context.

## Dependencies
Compile-time dependencies are the listed headers `<stdio.h>`, `<stdlib.h>`, `<cuda.h>`, `<cuda_runtime_api.h>`, `<cublas_v2.h>`, `<openacc.h>`. It also depends on CUDA/libgomp interoperability: the CUDA driver API, CUDART, and cuBLAS must all link and agree on the active device context. Dejagnu metadata in the header uses `dg-do`, `dg-additional-options`, `dg-require-effective-target`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. External GPU libraries are an integration boundary here: device pointers or contexts are handed across from OpenACC to CUDA/cuBLAS and then validated on return.

## Risks
The integration risk is context drift: if OpenACC or cuBLAS switches to a new context, mapped pointers become invalid across APIs and the numerical path may still look plausible until later operations crash. These files therefore treat context identity as a first-class invariant, not just a side effect.

## Test/Build Signals
Compilation must succeed with CUDA, CUDART, and cuBLAS linkage. Runtime success requires both the explicit context equality checks and the normalized SAXPY error bound to pass. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
