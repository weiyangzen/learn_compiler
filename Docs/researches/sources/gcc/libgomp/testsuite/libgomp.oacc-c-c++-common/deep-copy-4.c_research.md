# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/deep-copy-4.c

## Purpose
This test family validates OpenACC deep-copy and pointer-attachment semantics for structs, nested pointers, linked lists, mapped host objects, and attach/detach reference management.

## Important APIs/Data Structures
Local functions: `sum_nodes`, `insert`, `destroy`, `main`. Key OpenACC directives here are `#pragma acc parallel reduction(+:sum) present(head[ :1])`, `#pragma acc exit data detach(head->next)`, `#pragma acc enter data copyin(n[ :1])`, `#pragma acc enter data attach(head->next)`, `#pragma acc enter data attach(n->next)`, `#pragma acc exit data detach(n->next)`, and 3 more. Direct includes in this file are `#include <assert.h>`, `#include <stdlib.h>`.

## Control Flow
These files build a linked list incrementally. `insert` and `destroy` explicitly maintain attachment state for the `next` pointers, and `sum_nodes` traverses the list inside a `parallel reduction` while the head object is present on the device.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`, `<stdlib.h>`.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. These tests integrate the mapping table with attach/detach bookkeeping so pointer fields resolve to device allocations rather than stale host addresses.

## Risks
The main risk is stale attachment state after insertion or deletion, which would leave device-side pointers referencing freed or detached nodes. The pragma-based and library-call variants intentionally cover both APIs.

## Test/Build Signals
These are all run tests; success means every pointee observed on the host after the device phase matches the expected iteration count or traversal sum, and any `acc_is_present` checks match the intended cleanup state. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
