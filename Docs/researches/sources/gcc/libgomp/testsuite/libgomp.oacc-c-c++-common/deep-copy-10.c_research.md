# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/deep-copy-10.c

## Purpose
This test family validates OpenACC deep-copy and pointer-attachment semantics for structs, nested pointers, linked lists, mapped host objects, and attach/detach reference management.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc enter data copyin(m)`, `#pragma acc parallel loop copy(m.a[0:N]) async(i % 2)`, `#pragma acc parallel loop copy(m.b[0:N]) async((i + 1) % 2)`, `#pragma acc exit data copyout(m) wait(0, 1)`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
These variants focus on unstructured data lifetimes: they enter top-level structure mappings, repeatedly run kernels on pointed-to arrays, and then copy the structure back out. The individual files add async queue usage, sliced member copies, or manual `acc_attach`/`acc_detach` calls for chained dereferences.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`. The runtime queue model is a functional dependency: async queue IDs and waits must be honored consistently across compute and data directives.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. These tests integrate the mapping table with attach/detach bookkeeping so pointer fields resolve to device allocations rather than stale host addresses.

## Risks
The key hazards are losing attachment state across repeated iterations, mishandling non-zero array slices, or only attaching the innermost pointer while leaving outer structure links stale.

## Test/Build Signals
These are all run tests; success means every pointee observed on the host after the device phase matches the expected iteration count or traversal sum, and any `acc_is_present` checks match the intended cleanup state. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
