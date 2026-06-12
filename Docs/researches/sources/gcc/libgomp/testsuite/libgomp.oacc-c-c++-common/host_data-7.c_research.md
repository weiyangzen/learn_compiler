# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/host_data-7.c

## Purpose
This family validates `host_data use_device` semantics and the interaction between OpenACC device mappings and external GPU-facing APIs.

## Important APIs/Data Structures
Local functions: `foo`, `main`. Key OpenACC directives here are `#pragma acc data copyin(host_p)`, `#pragma acc host_data use_device(p) if_present`, `#pragma acc data copy(p[0:100])`, `#pragma acc host_data use_device(p)`, `#pragma acc host_data use_device(p) if(cond)`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <assert.h>`, `#include <stdint.h>`.

## Control Flow
Each variant focuses on a different pointer substitution rule: direct argument substitution (`host_data-2.c`), nested data regions (`host_data-4.c` and `host_data-5.c`), calling a runtime copy helper inside `host_data` (`host_data-6.c`), or conditional substitution via `if`/`if_present` (`host_data-7.c`).

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`, `<stdint.h>`. Dejagnu metadata in the header uses `dg-additional-options`, `dg-prune-output`, `dg-note`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. External GPU libraries are an integration boundary here: device pointers or contexts are handed across from OpenACC to CUDA/cuBLAS and then validated on return.

## Risks
The common failure mode is substituting the wrong pointer representation at the `host_data` boundary. `host_data-7.c` also checks that `if_present` falls back cleanly to host pointers when no device mapping exists.

## Test/Build Signals
These are run tests. Success means the observed pointer identity or copied bytes match the intended host-versus-device substitution semantics under the active `ACC_MEM_SHARED` mode. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
