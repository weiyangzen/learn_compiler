# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/declare-5.c

## Purpose
This negative test ensures `#pragma acc declare present` is rejected when applied to a host local object that cannot legitimately be assumed present on a separate device.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc declare present (a)`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <stdio.h>`.

## Control Flow
`main` prints a checkpoint and then issues the invalid `declare present (a)` on a local array. There is no further control flow because the expected behavior is compilation/runtime failure.

## Dependencies
Compile-time dependencies are the listed headers `<stdio.h>`. Dejagnu metadata in the header uses `dg-skip-if`, `dg-output`, `dg-shouldfail`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. OpenACC declaration mapping is the integration boundary: data declared in one lexical scope must stay accessible across later kernels, routines, or helper calls.

## Risks
The risk is silent acceptance of an impossible present mapping, which would let later code assume a device object exists when it does not.

## Test/Build Signals
The expected signal is the checkpoint output followed by failure, as declared by `dg-shouldfail`. This is expected to fail in a controlled way; the meaningful signal is the stated diagnostic or output rather than normal completion.
