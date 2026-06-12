# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/nvptx-merged-loop.c

## Purpose
Exercises NVIDIA offload code-generation properties verified through RTL dump checks. It primarily exists to pin down a code-generation property on the NVPTX offload path.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc parallel num_workers(32) vector_length(32) copyout(ary[0:N])`, `#pragma acc loop worker vector`.
Key compile-time constants/macros: `N`.

## Control Flow
The file defines helper routines `__attribute__`, and `main` drives the end-to-end test sequence. The runtime path is intentionally small; the real signal comes from compiler dump inspection, while execution simply forces code generation for the targeted OpenACC region.

## Dependencies
Dependencies are limited to the C runtime and the OpenACC headers used by this one-file test.

## Integration Points
The integration point is NVIDIA offload code generation, validated through machine-RTL dump patterns rather than host-visible output. NVIDIA-only `dg` guards show that this behavior is expected only when the CUDA offload plugin is active.

## Risks
The file is primarily a regression guard, so its main risk is silent behavioral drift in libgomp or GCC lowering that still compiles but changes runtime state or diagnostics.

## Test/Build Signals
Execution mode directives: `run { target openacc_nvidia_accel_selected }`. The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract. Final dump checks: `scan-offload-rtl-dump "Merging loop .* into " "mach"`.
