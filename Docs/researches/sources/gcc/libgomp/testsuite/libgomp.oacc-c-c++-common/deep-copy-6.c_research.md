# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/deep-copy-6.c

## Purpose
This test family validates OpenACC deep-copy and pointer-attachment semantics for structs, nested pointers, linked lists, mapped host objects, and attach/detach reference management.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc data copy(v)`, `#pragma acc data copy(v.b[ :n])`, `#pragma acc parallel loop`. Runtime/library entry points referenced directly include `acc_copyin`, `acc_attach`, `acc_detach`, `acc_copyout`, `acc_is_present`. Direct includes in this file are `#include <stdlib.h>`, `#include <assert.h>`, `#include <openacc.h>`.

## Control Flow
Most variants allocate one or more pointer-bearing structures, establish device mappings with `copy`, `enter data`, `acc_copyin`, or `acc_map_data`, update pointees inside kernels, and then compare host memory after copyout. Some files intentionally omit mapping the enclosing structure or use arrays of structs to exercise reference counting and implicit attach behavior.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<assert.h>`, `<openacc.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. These tests integrate the mapping table with attach/detach bookkeeping so pointer fields resolve to device allocations rather than stale host addresses.

## Risks
The common risk is that a runtime copies the top-level bytes but does not repair or retain the pointee mappings correctly. Variants such as `deep-copy-6.c`, `deep-copy-7.c`, and `deep-copy-8.c` also guard reference-count behavior when data regions are entered multiple times or when a struct is device-mapped manually.

## Test/Build Signals
These are all run tests; success means every pointee observed on the host after the device phase matches the expected iteration count or traversal sum, and any `acc_is_present` checks match the intended cleanup state. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
