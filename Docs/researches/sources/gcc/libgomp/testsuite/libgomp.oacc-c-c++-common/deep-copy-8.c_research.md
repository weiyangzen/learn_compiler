# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/deep-copy-8.c

## Purpose
This test family validates OpenACC deep-copy and pointer-attachment semantics for structs, nested pointers, linked lists, mapped host objects, and attach/detach reference management.

## Important APIs/Data Structures
Local functions: `test`, `main`. Key OpenACC directives here are `#pragma acc enter data copyin(v)`, `#pragma acc enter data copyin(v.a, v.b[ :n], v.c[ :n], v.d[ :n])`, `#pragma acc parallel loop`, `#pragma acc exit data copyout(v.b[ :n])`, `#pragma acc exit data copyout(v.c[ :n])`, `#pragma acc exit data copyout(v.d[ :n])`, and 2 more. Runtime/library entry points referenced directly include `acc_malloc`, `acc_map_data`, `acc_memcpy_to_device`, `acc_is_present`, `acc_deviceptr`, `acc_unmap_data`, `acc_free`. Direct includes in this file are `#include <stdlib.h>`, `#include <assert.h>`, `#include <openacc.h>`.

## Control Flow
Most variants allocate one or more pointer-bearing structures, establish device mappings with `copy`, `enter data`, `acc_copyin`, or `acc_map_data`, update pointees inside kernels, and then compare host memory after copyout. Some files intentionally omit mapping the enclosing structure or use arrays of structs to exercise reference counting and implicit attach behavior.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<assert.h>`, `<openacc.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. These tests integrate the mapping table with attach/detach bookkeeping so pointer fields resolve to device allocations rather than stale host addresses.

## Risks
The common risk is that a runtime copies the top-level bytes but does not repair or retain the pointee mappings correctly. Variants such as `deep-copy-6.c`, `deep-copy-7.c`, and `deep-copy-8.c` also guard reference-count behavior when data regions are entered multiple times or when a struct is device-mapped manually.

## Test/Build Signals
These are all run tests; success means every pointee observed on the host after the device phase matches the expected iteration count or traversal sum, and any `acc_is_present` checks match the intended cleanup state. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
