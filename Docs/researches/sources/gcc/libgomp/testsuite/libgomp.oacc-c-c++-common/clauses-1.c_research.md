# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/clauses-1.c

## Purpose
This run test covers a broad matrix of OpenACC data clauses on `parallel` regions, mixing directive clauses with runtime library helpers such as `acc_copyin`, `acc_delete`, `acc_map_data`, and `acc_is_present`.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel copyin (a[0:N]) copyout (b[0:N])`, `#pragma acc parallel present_or_copyin (a[0:N]) copyout (b[0:N])`, `#pragma acc parallel copyin (a[0:N]) present_or_copyout (b[0:N])`, `#pragma acc parallel copy (a[0:N]) copyout (b[0:N])`, `#pragma acc parallel present_or_copy (a[0:N]) present_or_copy (b[0:N])`, `#pragma acc parallel copyin (a[0:N]) create (c[0:N]) copyout (b[0:N])`, and 8 more. Runtime/library entry points referenced directly include `acc_is_present`, `acc_copyin`, `acc_delete`, `acc_malloc`, `acc_map_data`, `acc_deviceptr`, `acc_unmap_data`, `acc_free`, `acc_memcpy_from_device`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <openacc.h>`, `#include <string.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <stdbool.h>`.

## Control Flow
The `main` routine repeatedly reinitializes host arrays and then executes small kernels under different clause combinations like `copyin`, `copyout`, `present_or_copyin`, `pcopyout`, `present`, `deviceptr`, and `create`. After each region it inspects both numerical results and mapping state to verify which copies should remain present on the device.

## Dependencies
Compile-time dependencies are the listed headers `<openacc.h>`, `<string.h>`, `<stdio.h>`, `<stdlib.h>`, `<stdbool.h>`. Dejagnu metadata in the header uses `dg-do`, `dg-skip-if`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
This file is sensitive to mapping-table reference counts and clause precedence. A regression can show up as stale device presence, unexpected copy-back behavior, or incorrect interpretation of already-present mappings.

## Test/Build Signals
A passing run requires all numerical checks to succeed and every `acc_is_present` query to match the intended lifetime of each mapping. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
