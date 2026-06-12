# Research: sources/gcc/libitm/libitm_i.h

## Purpose
Declares libitm's internal transaction structures, restart taxonomy, per-thread state, and backend dispatch entrypoints.

## Important APIs/Data Structures
Defines `gtm_restart_reason`, `gtm_alloc_action`, `gtm_transaction_cp`, `gtm_undolog`, `gtm_rwlog_entry`, and the central `gtm_thread` object. `gtm_thread` holds undo/read/write logs, allocation/user-action trees, nesting state, EH bookkeeping, retry counters, shared-state publication, and serial-lock participation.

## Control Flow
This header organizes how runtime pieces cooperate: begin/restart paths, commit/rollback hooks, nested checkpoints, allocation management, retry strategy selection, and dispatch switching.

## Dependencies
Includes `libitm.h`, `config.h`, atomics, `target.h`, `rwlock.h`, `aatree.h`, `dispatch.h`, `containers.h`, and TLS support.

## Integration Points
Nearly every libitm source file in this work item consumes this header. It is the shared contract between algorithms (`method-*`), recovery (`local.cc`, `useraction.cc`, `eh_cpp.cc`), querying (`query.cc`), and retry selection (`retry.cc`).

## Risks
It centralizes invariants around `shared_state`, serial mode flags, and nesting checkpoints. Small layout or semantic changes can cascade into rollback, privatization, and TLS bugs.

## Test/Build Signals
Indirectly exercised by all runtime tests. `stackundo.c`, `cancel.c`, `reentrant.c`, and `txrelease.c` map particularly closely to fields and hooks declared here.
