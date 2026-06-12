# Research: sources/linux/drivers/scsi/esas2r/esas2r_io.c

## Purpose

`esas2r_io.c` implements request submission, firmware inbound-list posting, scatter/gather list construction, timer-driven heartbeat/reset checks, task-management submission, bus reset staging, and request-abort marking. It is the producer side of the VDA queue and the owner of SGE/PRD DMA-list formatting.

## Important APIs/Data Structures

- `esas2r_start_request()` validates adapter and target state, translates driver target IDs to firmware virtual target IDs, and either completes immediately, starts locally, or defers the request.
- `esas2r_local_start_request()` places a request on `active_list`, sets `AF_FLASHING` for flash commits, and posts the VDA request.
- `esas2r_start_vda_request()` writes the request DMA address and size into the inbound list, advances/toggles the firmware write pointer, and notifies firmware through `MU_IN_LIST_WRITE`.
- `esas2r_build_sg_list_sge()` builds legacy VDA SGE chains using `struct atto_vda_sge`, allocating additional S/G pages as needed.
- `esas2r_build_prd_iblk()` and `esas2r_build_sg_list_prd()` build newer PRD lists, including per-interleave I-block segmentation for RAID I/O.
- `esas2r_timer_tick()` handles chip reset wait detection, discovery completion checks, heartbeat ping/timeout, uptime reset-throttle countdown, and deferred processing.
- `esas2r_send_task_mgmt()` sends device or target task-management commands and aborts affected deferred requests.
- `esas2r_reset_bus()` marks a bus reset for tasklet processing.
- `esas2r_ioreq_aborted()` removes a request from its queue and sets abort/busy status.

## Control Flow

Request submission starts with `esas2r_start_request()`. If the adapter is degraded or powering down, it completes immediately with selection or degraded status. For SCSI requests, it validates `target_id`, checks target presence, writes the firmware virtual target ID, and possibly completes with `RS_SEL`. Otherwise it takes `queue_lock`: if no reset, flash, discovery, or deferred backlog blocks submission, it calls `esas2r_local_start_request()`; otherwise it appends to `defer_list`.

Local start appends to `active_list` and calls `esas2r_start_vda_request()`. The inbound list index advances with wraparound and a toggle bit, the VDA request size is finalized, the inbound list source entry receives the request DMA address and size, and the write pointer is written to hardware. Completion is handled later by the interrupt path.

S/G building repeatedly asks `sgc->get_phys_addr()` for DMA spans, caps spans at firmware limits, allocates chain pages when the request-embedded list fills, and updates request size or chain offsets. PRD mode additionally recognizes read/write CDBs for RAID targets and splits data by interleave boundaries.

## Dependencies

The file depends on `esas2r.h` for adapter/request/target structures, queue flags, register access, S/G context helpers, VDA/PRD constants, SCSI opcode constants, discovery/timer/reset helpers, and deferred processing. It depends on initialization to allocate inbound lists and S/G pages, and on interrupt handling to complete requests placed on `active_list`.

## Integration Points

- SCSI queueing code builds requests and S/G contexts, then enters this file through `esas2r_start_request()` and `esas2r_build_sg_list()`.
- Discovery and flash paths use the same request submission functions but may be deferred or prioritized differently based on request type and flags.
- `esas2r_do_deferred_processes()` in interrupt handling calls `esas2r_local_start_request()` or discovery-local start when conditions clear.
- Timer ticks coordinate with discovery (`esas2r_disc_check_complete()`), heartbeat (`esas2r_force_interrupt()`), and chip reset recovery (`esas2r_local_reset_adapter()`).
- Task-management and bus-reset functions are invoked by SCSI error-handling paths through prototypes in the shared header.

## Risks

- Queue ordering and flags are delicate: requests are deferred when discovery, flash, or chip reset is pending, and an incorrect condition can starve I/O or start commands while firmware state is unsafe.
- SGE mode writes `address` with `cpu_to_le32(addr)` into a 64-bit field while marking `SGE_ADDR_64`; this is inherited behavior but is a point to verify carefully against firmware expectations.
- PRD mode assumes RAID interleave/block fields are valid and power-of-two aligned when it uses `t->inter_block - 1` masking.
- S/G builders are restartable after resource exhaustion, so callers must preserve `sgc` state if they retry.
- `esas2r_timer_tick()` can trigger local reset after heartbeat failure; false heartbeat failures will abort active I/O and remove targets.
- `esas2r_ioreq_aborted()` always removes `rq->req_list`; callers must only pass queued requests.

## Test/Build Signals

There are no file-local tests. Compile-time signals include references to SCSI opcodes, VDA request fields, PRD/SGE constants, and request helper prototypes. Runtime signals include successful command completions, no S/G resource failures under expected load, stable heartbeat, correct deferral during flash/discovery/reset, and successful SCSI error-handler task-management completions.
