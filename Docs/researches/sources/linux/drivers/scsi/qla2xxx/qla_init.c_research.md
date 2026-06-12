# Research: sources/linux/drivers/scsi/qla2xxx/qla_init.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a8ad85dc7b49_0001: lines 1-9694
- chunk_a34202c4c296_0002: lines 9695-10284

## Synthesized Findings

### chunk_a8ad85dc7b49_0001 lines 1-9694

# Chunk Research: chunk_a8ad85dc7b49_0001

Source path: `sources/linux/drivers/scsi/qla2xxx/qla_init.c`
Line range: 1-9694

## Scope

This chunk is the main body of the QLogic/Marvell `qla2xxx` Fibre Channel HBA initialization, discovery, firmware-loading, and recovery implementation. It starts with the file includes and local prototypes, then covers SRB lifetime helpers, asynchronous login/logout/discovery IOCBs, target-management commands, adapter initialization, PCI/NVRAM setup, firmware/RISC loading, ring initialization, loop/fabric discovery, ISP abort/restart recovery, and support for 81xx/82xx/83xx/84xx/27xx/28xx chip families.

The requested range ends at line 9694 inside the opening comment for `qla24xx_get_fcp_prio`; that function body and the later qpair/statistics helpers are outside this chunk.

## APIs And Entry Points

- SRB and timeout helpers: `qla2x00_sp_timeout`, `qla2x00_sp_free`, `qla2xxx_rel_done_warning`, `qla2xxx_rel_free_warning`, `qla2x00_get_async_timeout`, plus async IOCB timeout handling for login/logout/CT/marker/TMF paths.
- Async port-login APIs: `qla2x00_async_login`, `qla2x00_async_logout`, `qla2x00_async_prlo`, `qla2x00_async_adisc`, `qla24xx_async_gnl`, `qla24xx_async_prli`, `qla24xx_async_gpdb`, and the matching completion/event handlers.
- Discovery work-posting APIs: `qla24xx_post_gnl_work`, `qla24xx_post_prli_work`, `qla24xx_post_gpdb_work`, `qla24xx_post_newsess_work`, `qla_post_iidma_work`, and `qla_register_fcport_fn`.
- FC port object APIs: `qla2x00_alloc_fcport`, `qla2x00_free_fcport`, `qla2x00_set_fcport_state`, `qla2x00_clear_loop_id`, `qla2x00_update_fcport`.
- Task management APIs: `qla2x00_async_tm_cmd`, `qla24xx_async_abort_command`, and internal marker/TMF helpers used to serialize error handling and issue post-reset markers.
- Adapter initialization APIs: `qla2x00_initialize_adapter`, chip-specific `*_pci_config`, `qla2x00_isp_firmware`, `qla2x00_setup_chip`, `qla2x00_init_rings`, `qla2x00_fw_ready`, `qla2x00_configure_hba`, `qla2x00_configure_loop`, `qla2x00_perform_loop_resync`.
- Reset/recovery APIs: `qla2x00_quiesce_io`, `qla2x00_abort_isp_cleanup`, `qla2x00_abort_isp`, `qla2x00_restart_isp`, `qla2x00_reset_adapter`, `qla24xx_reset_adapter`, `qla82xx_restart_isp`, `qla83xx_nic_core_reset`.
- Firmware and flash image APIs: `qla2x00_load_risc`, `qla24xx_load_risc`, `qla81xx_load_risc`, `qla24xx_load_risc_flash`, `qla24xx_load_risc_blob`, image-status helpers for 27xx/28xx active image selection, and firmware dump/trace allocation helpers.
- Chip-family support APIs: `qla81xx_nvram_config`, `qla24xx_nvram_config`, `qla2x00_nvram_config`, `qla84xx_get_chip`, `qla84xx_put_chip`, `qla84xx_init_chip`, `qla83xx_reset_ownership`, IDC ack/control helpers, and MCTP dump support.

## Control Flow

Adapter bring-up flows through `qla2x00_initialize_adapter`: clear runtime state, configure PCI, reset the chip, validate flash, read flash/NVRAM data, choose FC4 priority, optionally diagnose and load firmware, initialize rings, initialize 84xx/83xx shared chip state, read FCP priority config for older 24xx/25xx devices, and publish the driver version.

Firmware setup is layered behind `ha->isp_ops`. `qla2x00_setup_chip` loads RISC firmware from request-firmware blobs or flash, verifies checksum, executes firmware, optionally restarts with long-range SFP/BPM settings, fetches firmware version/resources, initializes IOCB limits, allocates outstanding command arrays and dump buffers, then enables FCE/EFT tracing. Firmware-ready polling in `qla2x00_fw_ready` repeatedly queries firmware state until ready, cable-down minimum wait, hang, or timeout conditions are reached.

Ring initialization in `qla2x00_init_rings` resets request/response rings, outstanding SRB slots, response signatures, ATIO queues, and firmware init-control-block ring pointers. It then updates firmware options, applies NPIV and EDIF payload constraints, starts firmware, and records whether firmware initialization succeeded.

Discovery starts from `qla2x00_loop_resync`, which waits for firmware ready, issues a marker, clears `LOOP_RESYNC_NEEDED`, and calls `qla2x00_configure_loop` until the loop stabilizes or retry budget expires. `qla2x00_configure_loop` decides between local-loop and fabric work based on topology and DPC flags. Local-loop discovery reads ID lists and port databases. Fabric discovery logs into SNS, registers FDMI/FC4/node-name data when requested, then either starts asynchronous scan or synchronously scans fabric devices with GID_PT/GPN_ID/GNN_ID/GFPN_ID/GFF_ID or GA_NXT fallback.

Remote-port login is a state machine around `fcport->disc_state`, firmware login state, RSCN generation, login generation, topology, target/initiator/dual mode, NVMe-vs-FCP priority, and EDIF state. Async completions build `event_arg` objects and route into PLOGI/PRLI/GPDB/ADISC/GNL handlers. Many handlers compare SRB-captured `gen1`/`gen2` against current `rscn_gen`/`login_gen` before mutating sessions; stale completions either replay RSCN, schedule deletion, or set `RELOGIN_NEEDED`.

ISP abort recovery starts with `qla2x00_abort_isp_cleanup`, which stops normal I/O, purges mailbox waits, marks devices lost across vports, clears async request flags, resets chip-generation counters, and aborts outstanding commands. `qla2x00_abort_isp` then reloads NVRAM, updates per-port NVMe/FCP preference, restarts firmware/rings, re-enables interrupts, manages retry counts, and replays vport abort/reinit paths. `qla82xx_restart_isp` is the P3P/82xx-specific restart path with similar ring, firmware-ready, marker, trace, and vport recovery logic.

## State And Data Effects

- `vha->flags`, `vha->dpc_flags`, `vha->device_flags`, `vha->loop_id`, `vha->d_id`, `vha->node_name`, `vha->port_name`, `vha->fcport_count`, scan fields, and statistics are initialized, cleared, or advanced throughout bring-up, discovery, and recovery.
- `ha->flags`, `ha->isp_abort_cnt`, `ha->chip_reset`, `ha->base_qpair->chip_reset`, `ha->current_topology`, `ha->operating_mode`, `ha->switch_cap`, `ha->fw_options`, resource counters, firmware dump state, FCE/EFT buffers, and queue maps are central mutable hardware state.
- `fc_port_t` objects carry discovery and login state: WWNs, port IDs, loop IDs, FC4 type, port type, login retry budget, generation counters, scan state, EDIF state, conflict pointers, async flags, target-session metadata, and remote-port registration data.
- Queue state includes request/response ring pointers, indices, queue IDs, outstanding SRB arrays, ATIO queue pointers, qpair resource limits, and multi-queue initialization status.
- Synchronization uses `ha->hardware_lock`, `ha->vport_slock`, `ha->tgt.sess_lock`, `vha->work_lock`, qpair locks, mutexes for optrom/84xx firmware update/mq management, atomics for loop state/timers and reference counts, completions for abort/TMF/mailbox operations, and krefs for SRB and 84xx shared chip lifetime.
- Hardware-visible state is changed through PCI config space writes, MMIO register writes, mailbox commands, flash/optrom reads, DMA-coherent buffers for queues/CT/GNL/GPDB/FCE/EFT/MCTP, and firmware load fragments staged through request-ring memory.

## Dependencies

- Local headers `qla_def.h`, `qla_gbl.h`, `qla_devtbl.h`, and `qla_target.h` supply core structs, macros, chip predicates, mailbox helpers, target-mode hooks, and global driver configuration.
- Linux subsystems used here include PCI, SCSI FC transport remote ports, firmware loading, DMA coherent allocation, timers, workqueues, completions, atomics, spinlocks, mutexes, krefs, vmalloc, and optional SPARC Open Firmware WWN properties.
- Chip-specific behavior is delegated through `ha->isp_ops`, especially `pci_config`, `reset_chip`, `chip_diag`, `load_risc`, `config_rings`, `update_fw_options`, `nvram_config`, `read_nvram`, `read_optrom`, `get_flash_version`, `fabric_login`, and interrupt enable/disable operations.
- Discovery depends on many mailbox/SNS helpers defined elsewhere, including adapter ID, data-rate, port database, ID list, GID_PT/GPN_ID/GNN_ID/GFPN_ID/GFF_ID/GA_NXT, FDMI, FC4 registration, fabric login/logout, local-device login, and management-server login.
- Target-mode and EDIF integration depends on `qlt_*` and `qla_edif_*` helpers for session deletion, target notifications, NVRAM staging, ATIO processing, authentication events, and SA-list cleanup.
- NVMe-FC integration depends on `qla_nvme_register_hba`, `qla_nvme_register_remote`, `NVME_TARGET`, `NVME_FCP_TARGET`, and FC4 priority helpers.
- Firmware/image handling depends on request-firmware blobs, flash layout table region addresses, firmware dump template validators/sizers, secure 28xx ROM flash loading, and 82xx/83xx IDC/NIC-core helper routines.

## Risks And Invariants

- SRB lifetime is kref-sensitive. Timeout, abort, completion, and synchronous wait paths must release exactly the references they own; double-completion or stale outstanding-command entries can lead to use-after-free or leaked firmware resources.
- Async discovery depends on generation checks. Missing `rscn_gen`, `login_gen`, or `chip_reset` validation can let stale completions resurrect deleted sessions or overwrite newer login state.
- `FCF_ASYNC_SENT` and `FCF_ASYNC_ACTIVE` must be cleared on all failure paths. Several error exits repost work after clearing flags; changing that order risks permanent relogin stalls or duplicate IOCBs.
- Loop ID allocation is shared across vports and guarded by `ha->vport_slock`. Forgetting to clear or reserve IDs correctly can collide with firmware-assigned NPort handles, SNS, management-server IDs, or other sessions.
- Discovery code intentionally treats no-cable, loop-transition, target-only, N2N, FL/F/NL topologies, EDIF, FCP2, NVMe, and dual mode differently. Simplifying those branches can break real fabric recovery behavior.
- Reset paths depend on ordering: quiesce/cleanup, mailbox purge, mark devices lost, abort outstanding commands, reload NVRAM, restart firmware/rings, enable interrupts, then resync loop and vports. Enabling interrupts or marking online too early can race with stale queue state.
- Firmware loading uses request-ring memory as staging DMA. Transfer sizes, endian swapping, flash-region choice, firmware-template parsing, and secure-adapter paths must match the chip family.
- NVRAM fallback defaults intentionally produce "functioning yet invalid WWPN" defaults. These defaults should not be mistaken for valid identity data.
- The 83xx IDC reset protocol assumes locks, driver-presence bits, reset-owner selection, driver ack, and device-state transitions are coordinated across PCI functions. Bugs here can wedge shared NIC/FCoE firmware.
- Several loops poll hardware with bounded delays. Timeout constants and state checks protect boot/recovery latency and should not be converted to unbounded waits.

## Unresolved Cross-Chunk References

- Lines after 9694 contain the body of `qla24xx_get_fcp_prio`, `qla24xx_update_fcport_fcp_prio`, `qla24xx_update_all_fcp_prio`, qpair create/delete helpers, and statistics/port isolation APIs. This chunk only sees calls to FCP-priority update paths and the beginning of the `qla24xx_get_fcp_prio` comment.
- Definitions for most mailbox, SNS, fabric, target-mode, EDIF, NVMe, firmware-template, flash-layout, and IDC helpers are outside this chunk and must be resolved in neighboring qla2xxx files.
- Struct field semantics for `scsi_qla_host_t`, `qla_hw_data`, `fc_port_t`, `srb_t`, `srb_iocb`, queue structs, NVRAM/init-cb layouts, and firmware/image status structures come from headers outside the chunk.
- The complete `ha->isp_ops` table construction is outside this range, so this chunk shows call sites but not how chip models bind to specific implementations.
- The async work event dispatcher that consumes posted `QLA_EVT_*` work items is outside this chunk; this report infers intent from event construction and local handlers.


### chunk_a34202c4c296_0002 lines 9695-10284

# Chunk Research: chunk_a34202c4c296_0002

Source path: `sources/linux/drivers/scsi/qla2xxx/qla_init.c`
Line range: 9695-10284

## Scope

This chunk covers the tail of the FCP priority helpers, dynamic multi-queue pair creation/deletion, small statistics helpers used by vendor BSG commands, and host port disable/enable entry points. It does not include the earlier FCP priority configuration loader/validator, the mailbox command implementation for setting priority, the queue creation internals, or the BSG request framing code.

## APIs and Entry Points

- `qla24xx_get_fcp_prio(scsi_qla_host_t *vha, fc_port_t *fcport)` is a static helper that searches `ha->fcp_prio_cfg` for the first valid priority entry matching the local/remote PID pair or WWPN pair. It returns the configured tag or `-1` if no match is available.
- `qla24xx_update_fcport_fcp_prio(scsi_qla_host_t *vha, fc_port_t *fcport)` is exported through `qla_gbl.h` and is invoked from login/discovery paths and FCP priority BSG handling. It applies a priority to a single logged-in target port.
- `qla24xx_update_all_fcp_prio(scsi_qla_host_t *vha)` iterates `vha->vp_fcports` and applies FCP priority to each port. It returns the result of the last update attempt, not an aggregate success/failure.
- `qla2xxx_create_qpair(struct scsi_qla_host *vha, int qos, int vp_idx, bool startqp)` allocates and wires a request/response queue pair for MQ/NVMe use.
- `qla2xxx_delete_qpair(struct scsi_qla_host *vha, struct qla_qpair *qpair)` tears down a previously created qpair and frees queue-pair-local memory and DMA DSD chain allocations.
- `qla2x00_count_set_bits(uint32_t num)` counts set bits using Kernighan's loop and is used to size statistics responses.
- `qla2x00_get_num_tgts(scsi_qla_host_t *vha)` counts `FCT_TARGET` entries in `vha->vp_fcports`.
- `qla2xxx_reset_stats`, `qla2xxx_start_stats`, and `qla2xxx_stop_stats` reset host/target counters requested by a flags mask.
- `qla2xxx_get_ini_stats` serializes host-level and per-target counters into a `ql_vnd_host_stats_resp` buffer.
- `qla2xxx_get_tgt_stats` fills one target statistics entry for a supplied `fc_rport`.
- `qla2xxx_disable_port` and `qla2xxx_enable_port` implement vendor-managed port isolation toggles used by BSG management commands.

## Control Flow

FCP priority matching is data-driven. `qla24xx_get_fcp_prio` first requires both a priority configuration pointer and `ha->flags.fcp_prio_enabled`. It walks `ha->fcp_prio_cfg->entry[]`, skips entries without `FCP_PRIO_ENTRY_VALID`, then independently checks source/destination PID fields and source/destination WWPN fields when their validity flags are set. A PID field equal to `INVALID_PORT_ID` and a WWPN equal to all ones are treated as wildcards. A match requires either both PID sides or both WWPN sides to match. If the matching entry has `FCP_PRIO_ENTRY_TAG_VALID`, its `tag` becomes the priority; otherwise the function still stops scanning and returns `-1`.

`qla24xx_update_fcport_fcp_prio` rejects non-target ports and ports without a valid loop ID before looking up a priority. On P3P hardware it only stores the low nibble into `fcport->fcp_prio`. On other hardware it sends the priority through `qla24xx_set_fcp_prio`; only a successful mailbox result updates the cached `fcport->fcp_prio` and logs a change message.

`qla24xx_update_all_fcp_prio` has a simple list traversal with no early exit. Because `ret` is overwritten on every port, a later failure can hide an earlier success and a later success can hide earlier failures.

`qla2xxx_create_qpair` is gated by firmware multi-queue capability (`fw_attributes & BIT_6`), MSI-X enablement, and the global module settings `ql2xmqsupport` or `ql2xnvmeenable`. The successful path allocates `struct qla_qpair`, initializes locks and lists, claims a qpair ID under `ha->mq_lock`, selects a free MSI-X vector, links the qpair into `vha->qp_list`, then creates the response queue before the request queue. After the queues are connected, it maps the qpair to a CPU if needed, enables DIF/DIX support when hardware and module settings allow it, creates an SRB mempool, creates a buffer pool sized from the request queue, marks the qpair online, and sets `vha->flags.qpairs_available`.

The qpair create failure path is label-based and unwinds in reverse order: buffer pool failure destroys the SRB mempool, mempool failure deletes the request queue, request queue failure deletes the response queue, response queue failure releases MSI-X/list/map/qpair ID state under `ha->mq_lock`, and all failures free the qpair object.

`qla2xxx_delete_qpair` marks `delete_in_progress`, frees the buffer pool, deletes request and response queues, releases any DMA DSD chain entries still linked on `qpair->dsd_list`, then removes the qpair from `queue_pair_map`, clears its ID bit, decrements `num_qpairs`, unlinks it from `vha->qp_list`, updates qpair availability flags when the list becomes empty, destroys the SRB mempool, and frees the qpair. If request or response queue deletion fails, it returns early after `qla_free_buf_pool`, leaving later qpair bookkeeping intact.

The statistics path splits response sizing from response filling. BSG code outside this chunk computes the required payload length using the same bit-count and target-count helpers before calling `qla2xxx_get_ini_stats`. Inside this chunk, `qla2xxx_get_ini_stats` writes entries in a fixed order for each requested initiator counter flag, then appends one target short-link-down entry per `FCT_TARGET` with an `rport` when `QLA2XX_TGT_SHT_LNK_DOWN` is requested. Reset/start/stop share the same reset implementation.

Port disable sets `ha->flags.port_isolated` first, checks PCI/register access and chip-down state, and if the VHA is online performs ISP abort cleanup and waits for session deletion. Port enable checks register access first, clears isolation, forces `vha->flags.online = 1`, sets `ISP_ABORT_NEEDED`, and wakes the DPC thread to reinitialize the adapter.

## State and Data Dependencies

- FCP priority depends on `ha->fcp_prio_cfg`, `ha->flags.fcp_prio_enabled`, `vha->d_id`, `vha->port_name`, `fcport->d_id`, `fcport->port_name`, `fcport->loop_id`, `fcport->port_type`, and `fcport->fcp_prio`.
- Qpair creation mutates `ha->num_qpairs`, `ha->qpair_qid_map`, `ha->queue_pair_map`, `qpair->id`, `qpair->vp_idx`, qpair list heads, qpair feature flags copied from `ha->base_qpair`, selected `qpair->msix->in_use`, `qpair->req`, `qpair->rsp`, `qpair->online`, `qpair->srb_mempool`, and `qpair->buf_pool`.
- Qpair deletion mutates the same maps/lists/flags and also drains `qpair->dsd_list` through `ha->dl_dma_pool`.
- Statistics use VHA counters (`hw_err_cnt`, `short_link_down_cnt`, `interface_err_cnt`, `cmd_timeout_cnt`, `reset_cmd_err_cnt`, `link_down_time`) and per-target counters (`tgt_short_link_down_cnt`, `tgt_link_down_time`) protected by `vha->hw->tgt.sess_lock` only for target-list counter reset and target-list stats reads.
- Port isolation is stored in `vha->hw->flags.port_isolated`; BSG dispatch outside this chunk uses that flag to deny most vendor commands while still permitting manage-port and host-stats commands.

## External Dependencies

- `qla24xx_set_fcp_prio` is implemented in `qla_mbx.c` and performs the firmware/mailbox operation for non-P3P priority updates.
- FCP priority configuration load, validation, enable/disable, and BSG command handling are outside this chunk in `qla_sup.c` and `qla_bsg.c`.
- `qla25xx_create_rsp_que`, `qla25xx_create_req_que`, `qla25xx_delete_rsp_que`, `qla25xx_delete_req_que`, `qla_create_buf_pool`, and `qla_free_buf_pool` are implemented in `qla_mid.c` and own queue ring allocation, firmware queue initialization, IRQ allocation/freeing, and buffer-pool memory.
- `qla_cpu_update` and `qla_83xx_start_iocbs` are inline helpers outside this chunk that set CPU affinity hints and request-queue doorbell behavior.
- `qla2x00_isp_reg_stat`, `qla_pci_set_eeh_busy`, `qla2x00_chip_is_down`, `qla2x00_abort_isp_cleanup`, `qla2x00_wait_for_sess_deletion`, `set_bit(ISP_ABORT_NEEDED, ...)`, and `qla2xxx_wake_dpc` integrate port isolation with PCI error handling, chip state, session teardown, and deferred adapter recovery.

## Risks and Edge Cases

- `qla24xx_get_fcp_prio` stops on a PID/WWPN match even if the entry lacks `FCP_PRIO_ENTRY_TAG_VALID`, so a later matching entry with a valid tag will not be considered.
- FCP priority match criteria ignore LUN range flags visible in `struct qla_fcp_prio_entry`; this chunk matches only PID pair or WWPN pair.
- `qla24xx_update_all_fcp_prio` returns only the last per-port result, which can misrepresent mixed success/failure across ports.
- Qpair ID allocation computes `find_first_zero_bit` before checking `ha->num_qpairs >= ha->max_qpairs`. If the bitmap and count ever diverge, the subsequent `set_bit(qpair_id, ...)` and map write rely on the count check being sufficient.
- On qpair creation, the chosen MSI-X vector is marked `in_use` before response/request queue creation. Failure unwinding clears it in this chunk, while lower-level response queue failures may also clear vector state through `qla25xx_free_rsp_que`; the shared ownership boundary is subtle.
- `qla2xxx_delete_qpair` frees the buffer pool before queue deletion. If queue deletion fails, the qpair remains mapped/listed but its buffer pool has already been freed.
- Statistics writers do not validate `data` or `size` directly; they assume the BSG caller precomputed and allocated a large enough buffer.
- `qla2x00_get_num_tgts` counts all `FCT_TARGET` ports, while `qla2xxx_get_ini_stats` only emits target entries that also have `fcport->rport`. If target ports without `rport` exist, the advertised `entry_count` can exceed the number of entries actually filled.
- `qla2xxx_get_tgt_stats` dereferences `rport->dd_data` as an `fc_port_t **` without local null checks; callers are expected to pass a valid rport associated with this driver.
- `qla2xxx_disable_port` sets `port_isolated` before the register-access check. If register access reports a PCI disconnect, the function returns `FAILED` with isolation still set.

## Unresolved Cross-Chunk References

- The chunk starts in the trailing comment for the previous function; the complete preamble and any earlier FCP priority helpers are in the preceding chunk.
- The lifecycle of `ha->fcp_prio_cfg` and the rules that validate `num_entries` are outside this range.
- The full semantics of `startqp`, firmware queue initialization, and how `qpairs_req_created`/`qpairs_rsp_created` are set or cleared are defined by queue-management code outside this chunk.
- The consumers of `vha->flags.qpairs_available`, `queue_pair_map`, CPU mapping, target qpair hints, and NVMe qpair selection are outside this range.
- The BSG request handlers that size buffers before calling the stats and port-management functions are outside this chunk.
- The DPC recovery path triggered by `ISP_ABORT_NEEDED` after port enable is outside this range.

