# Research: sources/linux/drivers/s390/scsi/zfcp_qdio.c

## Purpose

`zfcp_qdio.c` sets up, opens, closes, and drives the QDIO queues used by zfcp to exchange FSF requests and responses with the FCP adapter. It handles queue memory, interrupt polling, response processing, outbound completion accounting, SBAL recycling, queue error handling, and SCSI host queue-limit updates.

## Important APIs and Data Structures

Public functions include `zfcp_qdio_setup()`, `zfcp_qdio_destroy()`, `zfcp_qdio_open()`, `zfcp_qdio_close()`, `zfcp_qdio_send()`, `zfcp_qdio_sbal_get()`, `zfcp_qdio_sbals_from_sg()`, `zfcp_qdio_shost_update()`, and `zfcp_qdio_siosl()`. Internal helpers handle queue errors, zero SBALs, queue utilization accounting, request and IRQ tasklets, timers, SBAL chaining, and queue allocation.

The file operates on `struct zfcp_qdio` and `struct zfcp_qdio_req` from `zfcp_qdio.h`, QDIO buffers, qdio initialization descriptors, and adapter status flags.

## Control Flow

Setup allocates queue buffers, initializes QDIO with one input and one output queue, sets locks/tasklets/timers, and attaches the object to the adapter. Open establishes QDIO, reads SSQD capabilities, enables data division and multi-buffer mode when available, initializes response SBALs, posts all input buffers, marks QDIO up, enables tasklets, starts IRQ processing, and updates SCSI host limits.

Request construction happens under `req_q_lock` in FSF code. `zfcp_qdio_send()` accounts queue utilization, subtracts used SBALs, submits output buffers, schedules outbound completion processing, and advances the request index. Response IRQ processing inspects the input queue, calls `zfcp_fsf_reqid_check()` for each returned SBAL, and reposts input buffers. Request tasklet processing inspects completed output buffers, zeros them, increments free counts, and wakes waiters.

## Dependencies

The file depends on Linux module parameters, tasklets, timers, spinlocks, wait queues, qdio APIs, ccw device SIOSL logging, ERP helpers, FSF request ID completion, and debug HBA default-error tracing. It also uses SCSI host fields to publish scatter-gather limits derived from QDIO capabilities.

## Integration Points

FSF submission uses `zfcp_qdio_sbal_get()`, SBAL packing helpers, and `zfcp_qdio_send()`. QDIO response processing completes FSF requests by request ID. ERP opens and closes QDIO during adapter recovery and shutdown. Queue errors trigger adapter reopen or shutdown. SCSI integration consumes `sg_tablesize` and `max_sectors` updated by QDIO capability discovery.

## Risks

The request queue is shared by process-context senders and tasklet completion; `req_q_lock`, `stat_lock`, and IRQ disabling assumptions must remain correct. Multi-buffer and data-division feature detection changes SBAL limits, so off-by-one errors can corrupt queue layout. Queue error paths can run in tasklet context and must not sleep. `zfcp_qdio_siosl()` intentionally logs only once before shutdown. Failure to repost response buffers or recycle output buffers can stall all I/O.

## Test and Build Signals

Build signals include successful compilation against the s390 QDIO and ccw APIs. Runtime signals include QDIO establish/activate success, all response buffers posted, request queue free count decreasing and recovering, FSF completions arriving through response queue entries, queue full counters behaving under load, and ERP triggering on QDIO errors. Capability testing should cover both multi-buffer and non-multi-buffer modes.
