# Research: sources/llvm-project/libc/test/integration/src/threads/tss_test.cpp

## Purpose
Integration test for thread-specific storage APIs and destructor execution on thread exit.

## Important APIs/data structures
Uses `tss_t key`, `tss_create`, `tss_set`, `tss_get`, `tss_delete`, `thrd_create`, `thrd_join`, and a destructor that rewrites per-thread integer storage to `THREAD_DATA_FINIVAL`.

## Control flow
The main thread creates a key, stores and verifies `main_thread_data`, starts a child that stores and verifies `child_thread_data`, joins it, checks the child ran and its destructor updated the child value, then deletes the key.

## Dependencies
Depends on libc thread and TSS entry points plus `<threads.h>` status constants.

## Integration points
Verifies the TSS implementation participates in thread teardown, not just get/set lookup.

## Risks
Destructor timing is the sensitive area: failure can mean missing TSS cleanup, wrong key isolation, or premature deletion semantics.

## Test/build signals
Passing assertions require `thrd_success`, correct pointer identity from `tss_get`, child argument update to `THREAD_RUN_VAL`, and final child data value `THREAD_DATA_FINIVAL`.
