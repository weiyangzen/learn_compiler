# Research: sources/gcc/libgomp/testsuite/libgomp.c/interop-fr-1.c

## Purpose

Validates OpenMP interop object creation and foreign-runtime handle exposure for accelerator back ends such as CUDA, HIP, HSA, cuBLAS, or hipBLAS. The file probes vendor/framework identifiers plus device, context, stream, or library handles and then sanity-checks them with backend API calls or fallback declarations.

## Important APIs/Data Structures
- Primary OpenMP constructs: `interop`
- OpenMP APIs used: `omp_interop_none`, `omp_interop_t`, `omp_get_interop_type_desc`, `omp_ipr_fr_id`, `omp_ipr_fr_name`, `omp_ipr_vendor`, `omp_ipr_vendor_name`, `omp_ipr_device_num`, `omp_ipr_platform`, `omp_ipr_device`
- Backend/runtime symbols: `cuda`, `cuda_driver`, `hipDevice_t`, `cudaGetDeviceCount`, `hipCtx_t`, `cudaStream_t`, `hipStream_t`, `hsa_agent_t`, `hsa_queue_t`
- Local compile-time constants/macros: `#define DEFAULT_DEVICE -99`

## Control Flow
- `main` orchestrates the test by calling: `do_check`.
- Helper routines or outlined test kernels: `check_type`, `do_check`, `check_host`, `check_nvptx`, `check_gcn`.
- The execution path is pragma-driven: 36 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<omp.h>`, `"../libgomp.c-c++-common/on_device_arch.h"`
- Foreign accelerator runtime APIs are part of the dependency surface, so the test also checks ABI compatibility between OpenMP interop handles and backend library expectations.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.
- Interop objects are used as opaque handles handed off from libgomp to a foreign accelerator runtime; the file verifies that the integer and pointer properties are stable enough for downstream library calls.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks use `assert`, which means the intended signal is a precise API/property mismatch rather than silent numerical drift.
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.
