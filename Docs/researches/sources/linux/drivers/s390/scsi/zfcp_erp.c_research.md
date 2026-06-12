# Research: sources/linux/drivers/s390/scsi/zfcp_erp.c

## Purpose

`zfcp_erp.c` implements zfcp Error Recovery Procedures. It queues, serializes, executes, retries, dismisses, and cleans up recovery actions for adapters, remote ports, forced physical ports, and LUNs. It is the state machine that closes and reopens failing hardware paths and repropagates recovery to dependent objects.

## Important APIs and Data Structures

Public entry points include adapter, port, forced-port, and LUN reopen/shutdown helpers, status setters and clearers, ERP thread setup/kill/wait, `zfcp_erp_notify()`, `zfcp_erp_timeout_handler()`, and `zfcp_erp_adapter_reset_sync()`. The central object is `struct zfcp_erp_action`, embedded in adapters, ports, and zfcp SCSI devices. Internal enums describe action flags and results such as success, failure, continuation, dismissal, and low-memory retry.

The code uses adapter ERP lists (`erp_ready_head` and `erp_running_head`), `erp_lock`, per-object status atomics, retry counters, timers, SCSI host device iteration, and FC transport rport scheduling helpers.

## Control Flow

External callers block the target object, schedule SCSI rport blocking where needed, and enqueue a requested action under `erp_lock`. Enqueue logic first suppresses actions for already failed objects, checks whether a more severe action is required, acquires references, marks ERP in use, and appends the action to the ready list. The ERP kernel thread waits for ready actions, moves an action to running, and calls `zfcp_erp_strategy()`.

Strategy execution checks whether an outstanding FSF request timed out or was dismissed, runs the action-specific close/open step, and interprets the result. Adapter recovery closes QDIO, dismisses requests, reopens QDIO, exchanges config and port data, registers the SCSI host, posts status read buffers, and schedules port scan/name update work. Port recovery may close and reopen the FSF port, trigger GID_PN D_ID lookup, or perform forced physical close. LUN recovery closes and reopens the LUN handle. Successful higher-level recovery schedules follow-up recovery for children.

## Dependencies

The file depends on kthreads, timers, wait queues, SCSI host iteration, service level registration, QDIO open/close, FSF open/close/exchange helpers, FC discovery helpers, diagnostics caches, and SCSI transport registration/blocking functions declared in `zfcp_ext.h`.

## Integration Points

FSF request handlers call `zfcp_erp_notify()` when an ERP-bound request completes. QDIO and FSF error paths call ERP reopen or shutdown helpers. FC RSCN and ADISC handling trigger port recovery. SCSI error handling triggers LUN or adapter reset helpers. Status propagation functions update adapter, port, and LUN common flags so transport blocking and unblocking stay aligned.

## Risks

ERP mixes multiple lifetime domains: adapter krefs, port device refs, SCSI device refs, and in-flight FSF request pointers. The code relies on strict lock ordering between `erp_lock`, `port_list_lock`, SCSI host lock, request list lock, and object refs. Follow-up actions can replace or dismiss current actions, so stale pointers and double cleanup are risks. Low-memory handling can escalate to adapter recovery. Incorrect status propagation can leave rports registered before child LUNs are ready.

## Test and Build Signals

Build signals include successful compilation with SCSI, FC, QDIO, FSF, and diagnostics declarations. Runtime signals include adapter open recovery completing after QDIO and exchange data, port and LUN reopen sequences transitioning through expected ERP steps, timeout paths marking actions failed, and `zfcp_erp_wait()` returning only when ready and running lists are empty. Stress testing should cover link down/up, D_ID lookup failure, memory pressure, request dismissal during adapter shutdown, and repeated failures exceeding `ZFCP_MAX_ERPS`.
