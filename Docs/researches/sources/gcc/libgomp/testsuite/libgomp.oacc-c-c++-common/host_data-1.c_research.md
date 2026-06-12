# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/host_data-1.c

## Purpose
This family validates `host_data use_device` semantics and the interaction between OpenACC device mappings and external GPU-facing APIs.

## Important APIs/Data Structures
Local functions: `saxpy`, `validate_results`, `main`. Key OpenACC directives here are `#pragma acc routine`, `#pragma acc data copyin (x[0:N]) copy (y[0:N])`, `#pragma acc host_data use_device (x, y)`, `#pragma acc data create (x[0:N]) copyout (y[0:N])`, `#pragma acc kernels`, `#pragma acc data copyin (x[0:N]) copyin (a) copy (y[0:N])`, and 3 more. Runtime/library entry points referenced directly include `cuda`, `cuda_runtime_api`, `cublas_v2`, `cublasHandle_t`, `cublasCreate`, `cublasSaxpy`, `cublasDestroy`. Direct includes in this file are `#include <stdlib.h>`, `#include <math.h>`, `#include <openacc.h>`, `#include <cuda.h>`, `#include <cuda_runtime_api.h>`, `#include <cublas_v2.h>`.

## Control Flow
`main` computes a SAXPY reference on the host, then runs the same operation through cuBLAS inside `host_data use_device`, later through a pure OpenACC routine call, and finally through an `enter data` plus OpenACC compute path. `validate_results` checks that each path matches the host reference.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<math.h>`, `<openacc.h>`, `<cuda.h>`, `<cuda_runtime_api.h>`, `<cublas_v2.h>`. It also depends on CUDA/libgomp interoperability: the CUDA driver API, CUDART, and cuBLAS must all link and agree on the active device context. Dejagnu metadata in the header uses `dg-do`, `dg-additional-options`, `dg-require-effective-target`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. The file deliberately compares or mixes `kernels` and `parallel` execution paths, so it integrates multiple OpenACC lowering pipelines in one test. External GPU libraries are an integration boundary here: device pointers or contexts are handed across from OpenACC to CUDA/cuBLAS and then validated on return.

## Risks
The integration risk is passing host pointers into cuBLAS when device pointers are required, or mishandling device addresses after data was introduced through `enter data` rather than a lexical `data` region.

## Test/Build Signals
Compilation needs CUDA, CUDART, and cuBLAS linkage. Runtime success is each result vector matching the host SAXPY within the chosen tolerance. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
