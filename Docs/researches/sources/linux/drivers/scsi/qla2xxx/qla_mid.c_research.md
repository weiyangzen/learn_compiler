# Research: sources/linux/drivers/scsi/qla2xxx/qla_mid.c

## Purpose

`qla_mid.c` implements mid-layer support for NPIV virtual ports and multi-queue resources in the QLogic `qla2xxx` Fibre Channel driver. It manages vport identity allocation, vport enable/disable/configuration, vport event propagation, per-vport DPC work, vport host creation, request/response queue lifecycle, VP-to-host mapping, and a qpair DMA buffer pool used by IO paths.

The file sits between fabric/firmware mailbox control and SCSI/FC transport state. It turns FC transport vport requests into qla2xxx `scsi_qla_host_t` instances, maps firmware VP indices and port IDs back to hosts, and provisions queue resources for multi-queue or qpair operation.

## Important APIs and Data Structures

- `qla2x00_vp_stop_timer()` stops the per-vport timer for non-base vports.
- `qla24xx_allocate_vp_id()` and `qla24xx_deallocate_vp_id()` allocate and free firmware VP indices using `ha->vp_idx_map`, `ha->vp_list`, `ha->num_vhosts`, and the VP map.
- `qla24xx_vport_create_req_sanity_check()` validates FC transport vport creation requests: initiator role, NPIV support, fabric support, unique WWPN, and max vport count.
- `qla24xx_create_vhost()` creates a `scsi_qla_host_t` for an FC vport, sets WWNs, host limits, transport template, queue pointers, DPC flags, initial loop state, timer, and vport counters.
- `qla24xx_enable_vp()`, `qla24xx_disable_vp()`, `qla24xx_configure_vp()`, and `qla24xx_control_vp()` implement vport lifecycle around firmware VP config/control commands, SCR registration, session deletion, FC transport state updates, and device state marking.
- `qla2x00_alert_all_vps()` and `qla2x00_do_dpc_all_vps()` iterate `ha->vp_list` under `vport_slock`, use `vref_count` to guard live vports, and dispatch async events or deferred work to each vport.
- Queue APIs include `qla25xx_create_req_que()`, `qla25xx_create_rsp_que()`, `qla25xx_delete_req_que()`, `qla25xx_delete_rsp_que()`, and `qla25xx_delete_queues()`.
- VP mapping APIs include `qla_find_host_by_vp_idx()`, `qla_update_vp_map()`, and `qla_update_host_map()`, backed by `ha->vp_map`, `ha->vp_idx_map`, and a `btree` `host_map` keyed by 24-bit port ID.
- Buffer-pool APIs include `qla_create_buf_pool()`, `qla_free_buf_pool()`, `qla_get_buf()`, `qla_put_buf()`, and `qla_adjust_buf()`, using per-qpair bitmaps and arrays to cache FCP command DMA buffers.

## Control Flow

Vport creation starts with transport-layer validation in `qla24xx_vport_create_req_sanity_check()`. On success, `qla24xx_create_vhost()` allocates a new host, copies FC vport WWNs, allocates a VP index, reserves a management server loop ID, sets registration DPC bits, marks SCR as needed, starts a timer, inherits base queue/NVMe state, initializes SCSI host limits, and increments vport counters under `vport_lock`.

VP index allocation is serialized by `ha->vport_lock`. The allocator finds the first zero bit in `ha->vp_idx_map`, records it in `vha->vp_idx`, increments `num_vhosts`, appends the vhost to `ha->vp_list` under `vport_slock`, and updates `vp_map` under `hardware_lock`. Deallocation waits for `vref_count` to drain, removes the vhost from the list, resets the VP map, clears the bit, and decrements counts.

Vport enable first checks whether the physical port is link-ready and fabric topology is present. It then calls `qla24xx_modify_vp_config()` while holding `vport_lock`; success leaves the FC vport initializing until firmware reports ID acquisition. Configuration completion registers for SCRs through `qla2x00_send_change_request()`, configures the virtual HBA, marks the VP active, and updates FC transport state. Disable issues firmware VP disable/logouts when firmware is running, marks loop down, waits for session deletion, resets the AL_PA host map, marks devices dead, and sets FC transport state to disabled or failed.

Async events from the base response queue flow through `qla2x00_alert_all_vps()`. Loop-wide events are delivered to every live vport; port update and RSCN events are delivered only when the mailbox VP index matches. Per-vport DPC work in `qla2x00_do_dpc_vp()` handles VP index acquisition, PureX IOCBs, relogin scheduling, reset marker bits, and loop resync. The base host calls `qla2x00_do_dpc_all_vps()` when `VP_DPC_NEEDED` is set.

Request/response queue creation allocates kernel objects and coherent rings, finds free queue IDs under `ha->mq_lock`, populates `ha->req_q_map` or `ha->rsp_q_map`, sets PCI RID, VP index, QoS, shadow-register options, queue register pointers, MSI-X state, and optionally starts the queues through firmware mailbox helpers in `qla_mbx.c`. Deletion marks queue options with `BIT_0`, reinitializes firmware state as delete, then frees IRQs, coherent memory, bitmaps, maps, and command arrays.

VP maps are updated whenever a vport obtains or changes an N_Port ID. `qla_update_vp_map()` stores VP-index-to-host mappings and updates/removes the 24-bit port-ID btree entry. `qla_update_host_map()` wraps that operation by comparing the current `vha->d_id` with the new ID.

The qpair buffer pool lazily allocates DMA-pool buffers by tag. `qla_get_buf()` finds a free tag, allocates or reuses a buffer, tracks active and max usage, and marks the tag busy. `qla_put_buf()` clears the tag and may trigger `__qla_adjust_buf()` when a periodic snapshot asks for trimming. The base host periodically calls `qla_adjust_buf()` to trim unused per-qpair buffers after idle or down-trending periods.

## Dependencies

- The file includes `qla_def.h`, `qla_gbl.h`, and `qla_target.h`, plus kernel module, vmalloc/slab/list, delay, and SCSI transport headers.
- It depends on FC transport APIs such as `struct fc_vport`, `fc_vport_set_state()`, WWN conversions, and SCSI host templates/limits.
- Firmware-facing lifecycle depends on mailbox/IOCB helpers implemented elsewhere in the driver, especially `qla24xx_modify_vp_config()`, `qla24xx_control_vp()`, `qla2x00_send_change_request()`, `qla25xx_init_req_que()`, and `qla25xx_init_rsp_que()`.
- Discovery and session state dependencies include `fc_port_t`, `qla2x00_mark_device_lost()`, `qla2x00_set_fcport_state()`, `qla2x00_mark_all_devices_lost()`, `qla2x00_wait_for_sess_deletion()`, relogin/newsess work posting, and target-session deletion hooks.
- Concurrency depends on `vport_lock`, `vport_slock`, `hardware_lock`, `mq_lock`, qpair locks, atomics, wait queues, timers, workqueues, and kernel bit operations.
- DMA and queue setup depends on coherent ring allocation, DMA pools, MSI-X vectors, queue register mappings, and qla2xxx request/response queue structures.

## Integration Points

- FC transport vport create/delete/enable/disable paths use this file to allocate host state and coordinate firmware VP state.
- The mailbox layer supplies the actual VP config/control and queue initialization commands, while this file supplies lifecycle ordering and shared data-structure updates.
- The base physical host's DPC and async event paths call into `qla2x00_alert_all_vps()` and `qla2x00_do_dpc_all_vps()` so vports see fabric changes without each owning a physical interrupt source.
- Multi-queue and qpair creation use queue IDs and maps here, then firmware initialization in mailbox code, then response processing through `qla_do_work()` and `qla24xx_process_response_queue()`.
- Discovery code relies on `qla_find_host_by_vp_idx()`, `qla_update_vp_map()`, and `qla_update_host_map()` to route firmware VP index or N_Port ID events to the right `scsi_qla_host_t`.
- EDIF and NVMe feature state is propagated from the base host into vports or handled during vport disable/session deletion.

## Risks

- Vport list removal is guarded by `vref_count`, but deallocation falls back after a bounded wait and removes the vport even on timeout. Event or DPC traversal bugs around `vref_count` could produce use-after-free or stale map entries.
- VP index bounds are subtle. `qla24xx_control_vp()` rejects index zero and `vp_index >= ha->max_npiv_vports`, while allocation allows values up to `max_npiv_vports`; any off-by-one expectation mismatch with firmware would be adapter-visible.
- Several paths update `vp_map` and `host_map` under different locks (`hardware_lock`, `vport_slock`, or caller-held assumptions). New callers must preserve the intended lock context, especially because `qla_update_vp_map()` comments say `vport_slock` should be held.
- Queue creation failure paths must unwind maps, bitmaps, coherent DMA, outstanding command arrays, and IRQ state. Partial creation with `startqp` failures is a high-risk resource leak area.
- `qla25xx_create_req_que()` and `qla25xx_create_rsp_que()` return `0` on failure, which is also the base queue ID; callers must treat zero as failure for dynamically-created queues.
- Buffer-pool operations assume the qpair lock is held for get/put paths. Missing lock coverage can corrupt the bitmap or active counters.
- Vport enable/configure sequencing is tied to firmware ID acquisition events and DPC context; configuring too early from response-queue context is explicitly avoided.

## Test and Build Signals

- Build signals should include clean compilation of the qla2xxx driver with NPIV, MSI-X, multi-queue, target, FC-NVMe, and EDIF-related code paths enabled where possible.
- Vport smoke tests should create a valid NPIV vport, reject duplicate/base WWPNs, reject unsupported roles/fabric states, enable a vport after base link-up, receive ID acquisition, and transition FC transport state to active.
- Disable/delete tests should verify firmware VP disable, session deletion, device-lost marking, AL_PA host-map removal, timer stop, VP index bit clearing, and no vref timeout logs under normal traversal.
- Async and DPC tests should cover loop events delivered to all vports, RSCN/port update filtering by VP index, VP relogin scheduling, PureX processing, and loop resync on a vport.
- Queue tests should create and delete request/response queues with `startqp` enabled and disabled, cover allocation failures, MSI-X IRQ unwind, and queue ID bitmap reuse.
- Buffer-pool tests should exercise lazy allocation, reuse, active-count tracking, idle trimming, down-trend trimming, and lockdep coverage for `qla_put_buf()`.
