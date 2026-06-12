# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/mdc-refcount-2.c

## Purpose
Verify that OpenACC 'attach'/'detach' doesn't interfere with reference counting. Its purpose is to catch leaks, underflows, stale attachments, or finalize mistakes in the deep-copy bookkeeping layer.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc enter data attach(data_work)`, `#pragma acc exit data detach(data_work)`, `#pragma acc data copyin(data_work)`.
OpenACC runtime calls `acc_is_present`, `acc_update_self`, `acc_attach`, `acc_detach`, `acc_create`, `acc_copyin`, `acc_delete`.

## Control Flow
The file defines helper routines `test_`, `assert`, `test`, and `main` drives the end-to-end test sequence. The test repeatedly attaches, detaches, copies, deletes, or updates pointer-bearing objects to ensure deep-copy metadata and reference counters unwind in the intended order. Validation is mostly expressed through `assert`, so the program stops at the first broken invariant.

## Dependencies
Direct includes: `<assert.h>`, `<stdlib.h>`, `<openacc.h>`.

## Integration Points
The file exercises deep-copy descriptor management, especially how attachment metadata interacts with ordinary reference counting and finalize semantics. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
Attach/detach underflow, stale pointer translation, or mismatched finalize behavior would show up here as presence leaks or copied-back host pointers with the wrong value.

## Test/Build Signals
The pass condition is the usual self-checking run: the program returns successfully only if all invariants hold.
