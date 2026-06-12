# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-2-lib.c

## Purpose
This runtime-library variant validates asynchronous unstructured data regions using the `acc_*_async` API instead of directive syntax.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel present (a[0:N], b[0:N], N) async`, `#pragma acc loop`, `#pragma acc parallel present (a[0:N], b[0:N], N) async (1)`, `#pragma acc parallel present (a[0:N], b[0:N], N) wait (0) async (1)`, `#pragma acc parallel present (a[0:N], c[0:N], N) wait (0) async (2)`, `#pragma acc parallel present (a[0:N], d[0:N], N) wait (0) async (3)`, and 4 more. Runtime/library entry points referenced directly include `acc_copyin_async`, `acc_async_noval`, `acc_deviceptr`, `acc_memcpy_from_device_async`, `acc_wait`, `acc_update_device_async`, `acc_wait_all_async`, `acc_wait_async`, `acc_copyout_async`, `acc_delete_async`, and 1 more. Direct includes in this file are `#include <stdlib.h>`, `#include <assert.h>`, `#include <openacc.h>`.

## Control Flow
`main` allocates several vectors, seeds host data, creates device mappings with `acc_copyin_async` or `acc_update_device_async`, launches `parallel present` kernels on multiple async queues, and then copies data back with `acc_memcpy_from_device_async` or `acc_copyout_async`. Later phases chain queues together with explicit `acc_wait_async` dependencies before deleting the mapped scalar `N`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<assert.h>`, `<openacc.h>`. The runtime queue model is a functional dependency: async queue IDs and waits must be honored consistently across compute and data directives.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
This file is sensitive to queue ordering, stale dependencies, and incorrect interaction between runtime-library mapping calls and directive-based compute constructs. If a wait edge is dropped, the final reduction array `e` or one of the copied-back operands will diverge immediately.

## Test/Build Signals
Success means every `assert` on the copied-back vectors passes after the queue choreography finishes. The variety of async queue IDs is part of the intended coverage. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
