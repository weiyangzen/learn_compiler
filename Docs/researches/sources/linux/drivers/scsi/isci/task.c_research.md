# Research: sources/linux/drivers/scsi/isci/task.c

## Purpose
Implements the Intel ISCI libsas task submission and task-management path, including normal I/O dispatch, task abort, LUN reset, I_T nexus reset, and task-management completion handling.

## Important APIs/Data Structures
Key exported entry points are `isci_task_execute_task`, `isci_task_abort_task`, `isci_task_lu_reset`, `isci_task_query_task`, `isci_task_I_T_nexus_reset`, and `isci_task_request_complete`. The central data objects are `struct sas_task`, `struct isci_host`, `struct isci_remote_device`, `struct isci_request`, and `struct isci_tmf`; request tags are allocated through ISCI tag helpers and TMF status is returned with libsas `TMF_RESP_*` codes.

## Control Flow
Normal task execution looks up the ISCI remote device, checks I/O readiness, allocates a controller tag, refuses the task synchronously on missing device/queue pressure/aborted state, or builds and starts an ISCI request. TMF execution allocates a tag, builds a task request, starts it under `scic_lock`, resumes the remote node from abort suspension, waits on a completion, and terminates on timeout. Abort and reset paths first suspend/terminate outstanding traffic, then either complete locally for SMP/SATA/already-complete/gone targets or issue SSP abort/LUN-reset TMFs.

## Dependencies
Depends on libsas task semantics, SAS/SATA protocol helpers, Linux completions and spinlocks, ISCI host/device/request helpers, SCI controller task APIs, remote-device suspend/resume/terminate operations, and SAS phy reset helpers.

## Integration Points
These functions are intended for the ISCI SAS domain template and are called by libsas and SCSI error handling. Completion is called by the SCI core and bridges controller status back to TMF waiters, tag lifecycle, and device abort wait queues.

## Risks
The code has tight locking requirements across `ihost->scic_lock` and `task_state_lock`, and request/tag leaks are possible if error paths do not free tags consistently. Abort decisions depend on request flags such as `IREQ_COMPLETE_IN_TARGET` and device flags such as `IDEV_GONE`, so stale flags can cause skipped TMFs or redundant resets. Reset success is biased toward cleanup success even when the physical reset fails.

## Test/Build Signals
Build with the ISCI driver and libsas enabled. Useful validation includes normal SSP I/O submission, queue-full refusal, missing-device refusal, abort of live and already-completed tasks, SATA reset scheduling, SSP LUN reset completion and timeout, I_T nexus reset through local and remote phys, and tag accounting after failed starts.
