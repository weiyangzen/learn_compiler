# Research: sources/linux/fs/dlm/requestqueue.h

## Purpose
This header declares the recovery requestqueue API for saved normal DLM messages.

## Important APIs/Data Structures
It declares `dlm_add_requestqueue()`, `dlm_process_requestqueue()`, `dlm_wait_requestqueue()`, and `dlm_purge_requestqueue()`.

## Control Flow
Incoming messages are added while receive processing is blocked, recovery purges invalid entries, and saved messages are processed after locking resumes. The wait declaration indicates receive-side synchronization with queue draining.

## Dependencies
The declarations depend on `struct dlm_ls` and `struct dlm_message` from DLM internal headers.

## Integration Points
Included by recovery daemon and receive/lock code that needs to save, drain, wait for, or purge messages around recovery.

## Risks
The header declares `dlm_wait_requestqueue()`, so the implementation must exist in another compilation unit or build configuration; otherwise linking fails. Callers must hold or respect `ls_requestqueue_lock` semantics implemented in `requestqueue.c`.

## Test/Build Signals
Build/link signals include all declared functions resolving. Runtime signals include receive paths blocking behind saved-message replay and recovery purging stale directory traffic.
