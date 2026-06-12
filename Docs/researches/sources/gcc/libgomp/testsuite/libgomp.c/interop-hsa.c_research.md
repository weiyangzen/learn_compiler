# Research: sources/gcc/libgomp/testsuite/libgomp.c/interop-hsa.c

## Purpose

Validates OpenMP interop object creation and foreign-runtime handle exposure for accelerator back ends such as CUDA, HIP, HSA, cuBLAS, or hipBLAS. The file probes vendor/framework identifiers plus device, context, stream, or library handles and then sanity-checks them with backend API calls or fallback declarations.

## Important APIs/Data Structures
- Primary OpenMP constructs: `declare`, `end`, `target`, `interop`
- OpenMP APIs used: `omp_is_initial_device`, `omp_get_default_device`, `omp_interop_t`, `omp_interop_none`, `omp_interop_rc_t`, `omp_interop_fr_t`, `omp_get_interop_int`, `omp_ipr_fr_id`, `omp_irc_success`, `omp_ifr_hsa`
- Backend/runtime symbols: `hsalib`, `hsa_status_t`, `hsa_signal_create`, `hsa_signal_value_t`, `hsa_agent_t`, `hsa_signal_t`, `hsa_queue_load_write_index_relaxed`, `hsa_queue_t`, `hsa_signal_store_relaxed`, `hsa_signal_wait_relaxed`
- Local compile-time constants/macros: `#define STACKSIZE (100 * 1024)`, `#define HEAPSIZE (10 * 1024 * 1024)`, `#define ARENASIZE HEAPSIZE`

## Control Flow
- `main` orchestrates the test by calling: `get_kernel_ptr`.
- Helper routines or outlined test kernels: `get_kernel_ptr`.
- The execution path is pragma-driven: 7 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<omp.h>`, `<assert.h>`, `<dlfcn.h>`, `"../../../include/hsa.h"`, `"../../config/gcn/libgomp-gcn.h"`
- Testsuite gating/options: `/* { dg-additional-options "-ldl" } */`; `/* { dg-require-effective-target offload_device_gcn }`; `{ dg-additional-options -foffload=amdgcn-amdhsa } */`; `/* { dg-additional-options -Wno-deprecated-openmp } */`
- Foreign accelerator runtime APIs are part of the dependency surface, so the test also checks ABI compatibility between OpenMP interop handles and backend library expectations.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.
- Interop objects are used as opaque handles handed off from libgomp to a foreign accelerator runtime; the file verifies that the integer and pointer properties are stable enough for downstream library calls.

## Risks
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Runtime checks use `assert`, which means the intended signal is a precise API/property mismatch rather than silent numerical drift.
