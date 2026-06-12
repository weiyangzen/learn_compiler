# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/clauses-2.c

## Purpose
This negative test probes clause conflict handling by combining `present_or_create` with a range that overlaps an already mapped device object.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel copyin (a[0:N]) present_or_create (c[0:N+1]) copyout (b[0:N])`. Runtime/library entry points referenced directly include `acc_malloc`, `acc_map_data`, `acc_is_present`, `acc_deviceptr`, `acc_unmap_data`, `acc_free`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <openacc.h>`, `#include <string.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <stdbool.h>`.

## Control Flow
The program allocates device memory with `acc_malloc`, maps it to the host pointer `c` via `acc_map_data`, prints a checkpoint marker, and then enters a `parallel` region whose `present_or_create (c[0:N+1])` clause intentionally asks for a mapping wider than the existing one.

## Dependencies
Compile-time dependencies are the listed headers `<openacc.h>`, `<string.h>`, `<stdio.h>`, `<stdlib.h>`, `<stdbool.h>`. Dejagnu metadata in the header uses `dg-do`, `dg-skip-if`, `dg-output`, `dg-shouldfail`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The expected failure mode is duplicate or overlapping mapping detection. If the runtime accepts the mapping silently, later code could alias device storage incorrectly or corrupt mapping reference counts.

## Test/Build Signals
Test/build success here means the binary runs far enough to emit `CheCKpOInT`, then fails with the expected duplicate-mapping diagnostic named in the `dg-output` directives. This is expected to fail in a controlled way; the meaningful signal is the stated diagnostic or output rather than normal completion.
