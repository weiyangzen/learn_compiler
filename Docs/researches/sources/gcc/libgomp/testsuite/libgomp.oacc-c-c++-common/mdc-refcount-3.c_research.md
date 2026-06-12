# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/mdc-refcount-3.c

## Purpose
Variant of 'deep-copy-7.c'. Its purpose is to catch leaks, underflows, stale attachments, or finalize mistakes in the deep-copy bookkeeping layer.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc enter data copyin(v.a, v.b[0:n]) // 1`, `#pragma acc enter data pcopyin(v.b[0:n]) // 2`, `#pragma acc enter data pcopyin(v.b[0:n]) // 3`, `#pragma acc parallel loop present(v.a, v.b)`, `#pragma acc exit data detach(v.b) finalize`, `#pragma acc exit data detach(v.b)`, `#pragma acc exit data delete(v.a)`.
OpenACC runtime calls `acc_is_present`, `acc_detach_finalize`, `acc_detach`, `acc_delete`, `acc_copyout`.
Data structures: named structs: `struct dc`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The test repeatedly attaches, detaches, copies, deletes, or updates pointer-bearing objects to ensure deep-copy metadata and reference counters unwind in the intended order. Validation is mostly expressed through `assert`, so the program stops at the first broken invariant.

## Dependencies
Direct includes: `<stdlib.h>`, `<assert.h>`, `<openacc.h>`.

## Integration Points
The file exercises deep-copy descriptor management, especially how attachment metadata interacts with ordinary reference counting and finalize semantics. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
Attach/detach underflow, stale pointer translation, or mismatched finalize behavior would show up here as presence leaks or copied-back host pointers with the wrong value.

## Test/Build Signals
The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract.
