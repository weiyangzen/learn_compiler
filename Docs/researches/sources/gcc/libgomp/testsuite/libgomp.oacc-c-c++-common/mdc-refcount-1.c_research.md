# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/mdc-refcount-1.c

## Purpose
Exercises OpenACC deep-copy attachment and reference-count bookkeeping. Its purpose is to catch leaks, underflows, stale attachments, or finalize mistakes in the deep-copy bookkeeping layer.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc enter data attach(s.data)`, `#pragma acc exit data detach(s.data)`.
OpenACC runtime calls `acc_copyin`, `acc_create`, `acc_attach`, `acc_detach`, `acc_is_present`, `acc_delete`, `acc_copyout`.
Key compile-time constants/macros: `N`.
Data structures: named structs: `struct mystr`.

## Control Flow
The file defines helper routines `test`, and `main` drives the end-to-end test sequence. The test repeatedly attaches, detaches, copies, deletes, or updates pointer-bearing objects to ensure deep-copy metadata and reference counters unwind in the intended order. Validation is mostly expressed through `assert`, so the program stops at the first broken invariant.

## Dependencies
Direct includes: `<openacc.h>`, `<assert.h>`.

## Integration Points
The file exercises deep-copy descriptor management, especially how attachment metadata interacts with ordinary reference counting and finalize semantics. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
Attach/detach underflow, stale pointer translation, or mismatched finalize behavior would show up here as presence leaks or copied-back host pointers with the wrong value.

## Test/Build Signals
The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract.
