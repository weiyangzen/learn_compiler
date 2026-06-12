# Research: sources/gcc/libgomp/testsuite/libgomp.c/interop-hip-nvidia-full.c

## Purpose

Validates OpenMP interop object creation and foreign-runtime handle exposure for accelerator back ends such as CUDA, HIP, HSA, cuBLAS, or hipBLAS. The file probes vendor/framework identifiers plus device, context, stream, or library handles and then sanity-checks them with backend API calls or fallback declarations.

## Important APIs/Data Structures
- The file is small and keeps most state local to `main`, so the key structure is the loop body or offload region itself rather than a reusable data type.
- Local compile-time constants/macros: `#define __HIP_PLATFORM_NVIDIA__ 1`

## Control Flow
- Control flow is intentionally compact: the file enters one focused OpenMP/runtime scenario and then validates the final state immediately.

## Dependencies
- Headers: `"interop-hip.h"`
- Testsuite gating/options: `/* { dg-require-effective-target openacc_cudart } */`; `/* { dg-require-effective-target openacc_cuda } */`; `/* { dg-require-effective-target gomp_hip_header_nvidia } */`; `/* { dg-additional-options "-lcuda -lcudart -Wno-deprecated-declarations" } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run { target { offload_device_nvptx } } } */`
- Mode: `/* { dg-do link { target { ! offload_device_nvptx } } } */`
