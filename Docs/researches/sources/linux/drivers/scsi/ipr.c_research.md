# Research: sources/linux/drivers/scsi/ipr.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_09c107faca67_0001: lines 1-9237
- chunk_9a43dfe8a4c3_0002: lines 9238-10096

## Synthesized Findings

### chunk_09c107faca67_0001 lines 1-9237

# Chunk Research: chunk_09c107faca67_0001

Source: `sources/linux/drivers/scsi/ipr.c`
Line range: 1-9237

## Scope

This chunk contains nearly the entire IBM Power RAID SCSI adapter driver implementation through early probe-time PCI error-recovery waiting. It covers module metadata and parameters, chip tables, command block allocation and dispatch, async host-controlled notifications, error logging, dump collection, sysfs attributes, SCSI mid-layer hooks, interrupt handling, error recovery, adapter reset/bring-up state machines, PCI EEH callbacks, and memory/resource allocation. The chunk stops inside `ipr_wait_for_pci_err_recovery`, so later probe IRQ/MSI setup, full PCI driver registration, remove/shutdown paths, and module init/exit are cross-chunk.

## Major APIs And Entry Points

- Module configuration: global module params `max_speed`, `log_level`, `fastfail`, `transop_timeout`, `debug`, `dual_ioa_raid`, `max_devs`, `number_of_msix`, and `fast_reboot` initialize runtime behavior. Chip configuration tables map PCI IDs to SIS32/SIS64 register layouts, command limits, MSI capability, and BIST method.
- Command lifecycle helpers: `ipr_init_ipr_cmnd`, `ipr_reinit_ipr_cmnd`, `__ipr_get_free_ipr_cmnd`, `ipr_get_free_ipr_cmnd`, `ipr_do_req`, `ipr_send_command`, and `ipr_send_blocking_cmd` are the internal command API. Commands are DMA-backed `struct ipr_cmnd` objects linked between per-HRRQ free and pending lists, with completion by interrupt/timer callbacks.
- Async adapter notifications: `ipr_send_hcam`, `ipr_process_ccn`, `ipr_process_error`, `ipr_handle_config_change`, and `ipr_handle_log_data` implement HCAM command issuance and recycling for config-change and error-log notifications.
- SCSI host template callbacks: `ipr_queuecommand`, `ipr_eh_abort`, `ipr_eh_dev_reset`, `ipr_eh_host_reset`, `ipr_sdev_init`, `ipr_sdev_configure`, `ipr_sdev_destroy`, `ipr_target_destroy`, `ipr_scan_finished`, `ipr_change_queue_depth`, `ipr_biosparam`, and `ipr_ioa_info` populate `driver_template`.
- Sysfs and bin attributes: host attributes expose firmware version/type, log level, diagnostics, online state, reset, firmware update, iopoll weight, async error log, optional trace, and optional dump. Device attributes expose adapter handle, resource path, device ID, resource type, and raw mode.
- Interrupt APIs: `ipr_isr` handles primary HRRQ and other adapter interrupts; `ipr_isr_mhrrq` handles multi-HRRQ vectors; `ipr_iopoll` provides optional irq_poll processing for SIS64 secondary HRRQs; `ipr_process_hrrq` decodes response handles and dispatches completed commands.
- Reset and bring-up APIs: `ipr_initiate_ioa_reset`, `_ipr_initiate_ioa_reset`, and `ipr_reset_ioa_job` route a multi-stage reset job through shutdown, optional microcode download, reset-alert/BIST/config restore, dump/unit-check handling, adapter enablement, HRRQ identification, inquiries, config query, resource table rebuild, mode page programming, supported-device setup, and final reset completion.
- PCI EEH APIs visible here: `ipr_pci_error_detected`, `ipr_pci_mmio_enabled`, `ipr_pci_frozen`, `ipr_pci_slot_reset`, and `ipr_pci_perm_failure` integrate with Linux PCI error recovery. The function `ipr_wait_for_pci_err_recovery` begins at the chunk boundary but is incomplete.
- Allocation/free APIs: `ipr_alloc_mem`, `ipr_alloc_cmd_blks`, `ipr_free_mem`, `ipr_free_cmd_blks`, `ipr_free_irqs`, and `ipr_free_all_resources` manage coherent DMA tables, HRRQs, HCAM buffers, resource entries, trace buffers, reset workqueues, IO mappings, PCI regions, and SCSI host references.

## Control Flow

### Normal I/O Submission And Completion

`ipr_queuecommand` is the SCSI mid-layer submission path. It chooses an HRRQ with `ipr_get_hrrq_index`, rejects commands if the queue is blocked/dead/removing, pulls a free `ipr_cmnd`, initializes its IOARCB, copies the SCSI CDB, sets request type and task attributes based on resource type and raw mode, builds SIS32 or SIS64 IOADLs with `scsi_dma_map`, then links the command to the HRRQ pending queue and writes its DMA address to the adapter inbound register. SIS64 sends a 64-bit address with size bits; SIS32 writes a 32-bit address.

Completion starts in `ipr_process_hrrq`, which consumes response queue entries while the toggle bit matches, validates command index bounds against the HRRQ's min/max range, traces IOASC completion, and moves commands to a local done queue. `ipr_isr`, `ipr_isr_mhrrq`, or `ipr_iopoll` then deletes timers and invokes each command's `fast_done` callback outside the response-queue scan. For normal SCSI commands this reaches `ipr_scsi_done`, which sets residual count, unmaps DMA, calls `scsi_done`, completes any error-handler wait completion, and returns the command to the free list. Non-zero IOASC sense keys enter `ipr_erp_start`.

### Error Recovery For SCSI Commands

`ipr_erp_start` translates adapter IOASC outcomes into SCSI results and optional sense data. It handles driver-generated reset errors, resource-handle failures, selection timeout, sync required, media errors, bus resets, device bus status with autosense, non-optimized resources, and a default SCSI sense-key mapping. Generic SCSI check conditions without autosense on non-NACA devices send `CANCEL_ALL_REQUESTS` before issuing `REQUEST_SENSE`. ERP reuses the original command block after `ipr_reinit_ipr_cmnd_for_erp`, preserving the original `scsi_cmd` and using the command's embedded sense buffer. `__ipr_erp_done` copies sense data, marks sync-complete needed for non-NACA models, clears `in_erp`, unmaps DMA, calls `scsi_done`, and frees the command.

SCSI EH abort/reset paths coordinate with the same pending command lists. `ipr_cancel_op` verifies the target command is still outstanding, issues `CANCEL_ALL_REQUESTS` as a blocking internal command, and escalates to bus reset in `ipr_abort_timeout` if cancel times out. Device reset uses `IPR_RESET_DEVICE` via `ipr_device_reset`, and host reset calls `ipr_initiate_ioa_reset` then waits for `reset_wait_q`.

### Adapter Async Notifications

`ipr_send_hcam` sends a Host Controlled Async command when the init HRRQ allows commands; otherwise it returns the HCAM buffer to the free list. Config-change HCAMs complete through `ipr_process_ccn`, which calls `ipr_handle_config_change` on success. That function creates or updates `ipr_resource_entry` objects from SIS32/SIS64 config table wrappers, marks entries for SCSI add/remove, moves stale entries to free lists, and reissues the HCAM.

Error-log HCAMs complete through `ipr_process_error`. Successful completions call `ipr_handle_log_data`, which decodes IOASC, optionally reports SCSI bus resets, applies `ipr_error_table` log policy, formats overlay-specific data, increments `errors_logged`, and triggers adapter reset for `IPR_IOASC_NR_IOA_RESET_REQUIRED`. Processed HCAMs move to `hostrcb_report_q` for sysfs retrieval, a fresh HCAM is reclaimed from `hostrcb_free_q` or `hostrcb_report_q`, and a new log HCAM is sent.

### Reset And Bring-Up Pipeline

Reset is a job-step state machine driven by `ipr_reset_ioa_job`. It repeatedly invokes `ipr_cmd->job_step` while steps return `IPR_RC_JOB_CONTINUE`; async steps return `IPR_RC_JOB_RETURN` after arming timers or issuing commands. Failures with a sense key go to `job_step_failed`, defaulting to `ipr_reset_cmd_failed`, which logs and restarts reset.

`ipr_initiate_ioa_reset` rejects already-dead adapters, adjusts dump state on nested resets, tracks retry limits, may take the IOA offline after repeated failures, and starts `_ipr_initiate_ioa_reset` at `ipr_reset_shutdown_ioa`. `_ipr_initiate_ioa_reset` blocks new SCSI commands, sets `in_reset_reload`, takes a reset command block, stores the requested shutdown type, and enters the reset job.

The main reset route is:

- `ipr_reset_shutdown_ioa`: optionally sends `IPR_IOA_SHUTDOWN`, or skips to reset alert.
- `ipr_reset_ucode_download`: if `ucode_sglist` is set by sysfs firmware update, sends `WRITE_BUFFER` download-and-save and unmaps in `ipr_reset_ucode_download_done`.
- `ipr_reset_alert`: masks/clears interrupts, alerts the microprocessor, and waits before BIST/config lock.
- `ipr_reset_wait_to_start_bist` and `ipr_reset_block_config_access`: wait for critical-operation/config-space access conditions.
- `ipr_reset_start_bist`, `ipr_reset_slot_reset`, and `ipr_reset_reset_work`: perform PCI config BIST, MMIO BIST, or PCIe warm reset depending on chip and `needs_warm_reset`.
- `ipr_reset_restore_cfg_space`: restores PCI state, restores PCI-X command settings, re-enables IRQ balancing, fails outstanding ops, handles unit-check/dump states, then chooses bringdown completion, dump wait, or IOA enablement.
- `ipr_reset_enable_ioa` / `ipr_reset_next_stage`: initialize HRRQ memory, enable interrupts, set endian swap for SIS64, signal doorbell/destructive diagnostics, and wait for operational transition or SIS64 IPL stages.
- `ipr_ioafp_identify_hrrq`: sends Identify Host RRQ for each HRRQ, including 64-bit DMA address bytes and selected HRRQ id when multiple vectors exist.
- Inquiry chain: standard inquiry, page 0, page 3, capabilities page 0xD0, page 0xC4, optional cache parameter service action.
- `ipr_ioafp_query_ioa_cfg` and `ipr_init_res_table`: fetch and reconcile adapter config table into resource entries.
- Mode page chain: optional dual-IOA RAID page 24 mode sense/select, page 28 mode sense/select for SCSI bus attributes, then supported-device setup.
- `ipr_set_supported_devs`: iterates disk-like resources and sends `IPR_SET_SUPPORTED_DEVICES`, then `ipr_ioa_reset_done` re-enables commands, starts HCAMs, reports a VSET bus reset, wakes reset waiters, and schedules SCSI unblocking/add/remove work.

Bringdown/quiesce follows related but shorter steps through HCAM cancellation, outstanding command checks, interrupt masking, and `ipr_ioa_bringdown_done`, which marks HRRQs dead and wakes waiters.

### Dump Collection

Dump support is conditional on `CONFIG_SCSI_IPR_DUMP`. `ipr_alloc_dump` allocates a `struct ipr_dump` plus page pointer array and transitions `sdt_state` to `WAIT_FOR_DUMP`. Reset/unit-check paths move through `GET_DUMP`, `READ_DUMP`, `ABORT_DUMP`, and `DUMP_OBTAINED`.

`ipr_get_ioa_dump` reads the adapter mailbox for an SDT pointer, validates SIS32 format when applicable, builds a driver dump header with version/location/type/trace entries, reads the adapter Smart Dump Table using `ipr_get_ldump_data_section`, then copies each valid SDT segment into page-sized buffers with `ipr_sdt_copy`. SIS64 dump reads are direct register address/data loops; SIS32 dump reads use mailbox handshakes with IO debug acknowledge bits. Sysfs `dump` reads serialize the driver dump, SDT, and dump pages. Krefs protect dump memory while worker/sysfs readers operate.

### Probe-Visible Initialization

`ipr_probe_ioa_part2` marks probe done and starts adapter reset/enablement. `ipr_alloc_cmd_blks` partitions command IDs across HRRQs: HRRQ 0 owns internal commands when multiple HRRQs are enabled, and other HRRQs share base command capacity. Each command block is dma-pool allocated, pre-fills IOARCB host response handle, IOADL/IOASA DMA addresses, command index, sense buffer DMA, HRRQ id, and starts on its HRRQ free list. `ipr_alloc_mem` creates resource entries, VPD/control DMA memory, command blocks, HRRQs, config table, HCAMs, and trace buffer. `ipr_init_ioa_cfg` seeds lists, work items, wait queues, host geometry, max devices/config table size, bus attributes, labels, and HRRQ locks.

## State And Data Structures

- `struct ipr_ioa_cfg`: central per-adapter state. This chunk mutates flags for reset/reload, bringdown, unit-check, dump, scan, hard/warm reset, dual RAID, SIS64, config lock, probe done, SCSI block/unblock, plus `reset_retries`, `errors_logged`, `doorbell`, `sdt_state`, `ucode_sglist`, `reset_cmd`, `reset` job pointer, HRRQ count/index, and DMA/control pointers.
- `struct ipr_hrr_queue`: per-response-queue state. It owns host RRQ DMA memory, current/end/toggle pointers, free/pending command lists, lock selection, command id range, interrupt/command/dead/removing flags, and optional irq_poll state.
- `struct ipr_cmnd`: DMA-visible IOARCB/IOADL/IOASA plus software linkage, timer, work item, command callbacks (`fast_done`, `done`, `job_step`, `job_step_failed`), SCSI command pointer, embedded sense buffer, sibling link for abort escalation, and a union for shutdown type/HCAM/resource/sdev/time scratch.
- `struct ipr_resource_entry`: maintained in free/used lists. Visible fields include resource handle, bus/target/lun, SIS64 generated resource path/device id/LUN, inquiry data, type/flags/qmodel, `sdev`, add/remove flags, raw mode, ERP flags, reset flags, and sync-complete requirement. The full struct definition is in `ipr.h`, not this chunk.
- HCAM lists: `hostrcb_free_q`, `hostrcb_pending_q`, and `hostrcb_report_q` manage async buffers. A shortage can reclaim old report buffers.
- Dump state: `sdt_state` drives reset-worker interaction. `dump_timeout` distinguishes natural dump completion from timer-forced abort.
- Bitmaps: SIS64 target, array, and VSET IDs are allocated/cleared as resource entries appear/disappear or SCSI targets are destroyed.

## Dependencies

- Linux SCSI mid-layer: `Scsi_Host`, `scsi_cmnd`, `scsi_device`, `scsi_target`, `scsi_done`, `scsi_add_device`, `scsi_remove_device`, `scsi_block_requests`, `scsi_unblock_requests`, `scsi_report_bus_reset`, queue depth, queue limits, sense buffers, and error-handler return codes.
- Linux PCI and EEH/error recovery: `pci_dev`, config-space access, PCI command/BIST registers, PCI state save/restore, PCIe warm reset, `pci_channel_offline`, PCI error handler results, IRQ vectors, and DMA masks implied by later probe code.
- DMA and memory APIs: coherent DMA for config/VPD/HCAM/HRRQ, dma pool for command blocks, streaming DMA for SCSI SG and firmware SG, page/vmalloc dump storage, `sgl_alloc_order`, and endian conversion helpers.
- Kernel concurrency primitives: spinlocks, timers, completions, wait queues, workqueues, krefs, irq_poll, barriers (`wmb`), and capability checks for sysfs control paths.
- Hardware contract from `ipr.h`: IOASC values, register offsets, interrupt bits, IOARCB/IOASA layouts, config-table layouts, HCAM overlays, SDT dump formats, mode/inquiry pages, resource type constants, and queue response handle encoding.
- Optional build configuration: trace sysfs requires `CONFIG_SCSI_IPR_TRACE`; dump sysfs and dump capture require `CONFIG_SCSI_IPR_DUMP`.

## Risks And Edge Cases

- Locking is intricate. HRRQ 0 uses `host_lock`; secondary HRRQs use per-HRRQ locks. Several paths acquire host lock plus `_lock`, while interrupt and wait paths move commands between lists and call completions. Any future edits must preserve lock ordering and avoid calling sleeping APIs while holding spinlocks.
- Reset nesting is deliberately supported but fragile. `reset_cmd` identity checks, `sdt_state` transitions, command list moves, retry limits, and timer callbacks all interact. A stale timer or a command requeued to the wrong list can double-complete or leak a command block.
- `ipr_process_hrrq` trusts adapter response handles after min/max validation and moves commands to doneq before timer deletion. Invalid response handles trigger adapter reset; malformed adapter behavior can cause broad I/O failure.
- Dump handling can allocate many pages and copies adapter-supplied SDT lengths. The code clamps against max dump size and per-page limits, but partial dumps produce qualified success and require careful sysfs reader offset math.
- HCAM reclamation from `hostrcb_report_q` prevents starvation but can discard unread async error reports. The sysfs async log is a single-queue consumer model.
- Firmware update path trusts firmware header length enough to compute `src` and `dnld_size` after `request_firmware`; malformed firmware metadata could produce negative/invalid sizes if not validated elsewhere.
- `ipr_get_free_hostrcb` assumes at least one buffer exists either in free or report queues; if both were empty due to corruption, `list_del_init` would dereference NULL.
- `ipr_check_term_power` and `ipr_modify_ioafp_mode_page_28` assume page 28 exists after preceding mode sense succeeds. Failure fallback skips unsupported page 28 only for specific invalid-request IOASC; unexpected short/malformed mode data would be risky.
- Several sysfs stores use `simple_strtoul`/`strlen(buf)` and do minimal range checking. `iopoll_weight` is stricter; `log_level` and raw mode are not clamped to documented logical ranges here.
- SIS32 and SIS64 split paths carry different DMA address widths, IOADL formats, config-table identity rules, and dump mechanisms. Changes to common helpers need both hardware formats considered.
- The chunk ends at line 9237 inside `ipr_wait_for_pci_err_recovery`; its final wait condition, timeout handling, and callers are outside this chunk.

## Unresolved Cross-Chunk References

- Probe completion and IRQ setup after line 9237: helpers such as `name_msi_vectors`, `ipr_request_other_msi_irqs`, `ipr_test_intr`, `ipr_test_msi`, and `ipr_probe_ioa` begin after this chunk and are required to understand how `nvectors`, HRRQ count, IRQ handlers, DMA masks, BAR mappings, and `needs_hard_reset` are established.
- Removal/shutdown/module lifecycle after this chunk: `ipr_initiate_ioa_bringdown`, `__ipr_remove`, `ipr_remove`, `ipr_probe`, `ipr_shutdown`, PCI ID table, `ipr_driver`, reboot notifier, `ipr_init`, and `ipr_exit` determine cleanup ordering and global list use.
- `ipr_wait_for_pci_err_recovery` is incomplete in this chunk; later lines decide how probe waits on `eeh_wait_q` and handles offline PCI channels.
- The full definitions of `struct ipr_resource_entry`, HCAM overlays, SDT structs, mode pages, and inquiry pages live in `sources/linux/drivers/scsi/ipr.h`; this chunk depends heavily on those layouts but does not define them.
- The code references later or external macro helpers such as `for_each_hrrq`, `kzalloc_obj`, `kzalloc_objs`, `IPR_GET_RES_PHYS_LOC`, and many hardware constants from `ipr.h` or kernel headers.
- The actual PCI driver error-handler table using the visible EEH callbacks is outside this range, so registration-time guarantees for callback ordering are unresolved here.

## Research Notes

This chunk is a complete behavioral core for the driver. The most important mental model is that normal SCSI I/O, internal commands, async HCAMs, reset jobs, and firmware/dump actions all share the same DMA-backed command pool and HRRQ completion mechanism. The adapter reset state machine is the central recovery path: many independent events, including command timeouts, unit checks, PCI errors, sysfs resets, firmware update, diagnostics, and SCSI EH host reset, converge into `ipr_initiate_ioa_reset` and finish by rebuilding resource state and reissuing async HCAMs.


### chunk_9a43dfe8a4c3_0002 lines 9238-10096

# Chunk Research: chunk_9a43dfe8a4c3_0002

Source path: `sources/linux/drivers/scsi/ipr.c`
Line range: 9238-10096

## Scope

This chunk is the final lifecycle and registration section of the IBM Power RAID SCSI adapter driver. It begins in the tail of `ipr_wait_for_pci_err_recovery()`, then defines MSI/MSI-X vector setup helpers, the first-stage PCI/SCSI adapter probe, adapter bringdown/removal/shutdown paths, the supported PCI ID table, PCI error-handler and PCI driver registration objects, a reboot notifier that sends shutdown-prepare IOA commands, and the module init/exit functions.

The code is not a standalone subsystem. It ties together earlier reset, interrupt, allocation, SCSI host, sysfs, PCI error-recovery, and IOA command helpers. The chunk owns the high-level sequencing around those helpers: claiming PCI resources, mapping registers, selecting interrupt mode, allocating adapter memory, registering with the SCSI mid-layer, exposing sysfs files, tearing everything down, and registering/unregistering the module's PCI driver and reboot notifier.

## APIs And Entry Points

- `name_msi_vectors(struct ipr_ioa_cfg *ioa_cfg)` fills `ioa_cfg->vectors_info[i].desc` with per-vector names of the form `host<host_no>-<vector>`.
- `ipr_request_other_msi_irqs(struct ipr_ioa_cfg *ioa_cfg, struct pci_dev *pdev)` requests MSI/MSI-X vectors 1 through `nvectors - 1` using `ipr_isr_mhrrq` and `&ioa_cfg->hrrq[i]` as the IRQ cookie; on failure it frees previously requested secondary vectors.
- `ipr_test_intr(int irq, void *devp)` is a temporary IRQ handler for MSI testing. It sets `ioa_cfg->msi_received`, wakes `msi_wait_q`, and returns `IRQ_HANDLED`.
- `ipr_test_msi(struct ipr_ioa_cfg *ioa_cfg, struct pci_dev *pdev)` installs `ipr_test_intr` on vector 0, triggers an IO debug acknowledge interrupt via MMIO, waits up to `HZ`, and returns `0`, `-EOPNOTSUPP`, or a `request_irq()` error.
- `ipr_probe_ioa(struct pci_dev *pdev, const struct pci_device_id *dev_id)` is the first-stage adapter probe. It allocates `Scsi_Host`/`ipr_ioa_cfg`, finds chip metadata, claims and maps BAR0, sets DMA masks, allocates IRQ vectors, tests MSI, allocates driver DMA memory, saves PCI state, installs real IRQ handlers, selects reset method, and links the adapter into the global `ipr_ioa_head`.
- `ipr_initiate_ioa_bringdown(struct ipr_ioa_cfg *ioa_cfg, enum ipr_shutdown_type shutdown_type)` marks dump/reset state for shutdown and delegates to `ipr_initiate_ioa_reset()`.
- `__ipr_remove(struct pci_dev *pdev)` is the shared internal removal path. It waits for active reset/reload, marks HRRQs as removing, initiates normal bringdown, flushes work, removes the adapter from `ipr_ioa_head`, restores dump state if needed, and frees all resources.
- `ipr_remove(struct pci_dev *pdev)` is the PCI hot-remove callback. It removes trace/dump/async-error sysfs files, removes the SCSI host, then calls `__ipr_remove()`.
- `ipr_probe(struct pci_dev *pdev, const struct pci_device_id *dev_id)` is the PCI probe callback exposed through `struct pci_driver`. It calls `ipr_probe_ioa()`, starts second-stage IOA reset via `ipr_probe_ioa_part2()`, adds the SCSI host, creates sysfs files, enables scanning, initializes `irq_poll` for secondary HRRQs when applicable, and calls `scsi_scan_host()`.
- `ipr_shutdown(struct pci_dev *pdev)` is the PCI shutdown callback. It disables polling, waits out reset/reload, chooses normal or fast-reboot quiesce shutdown, initiates bringdown, waits for completion, and for SIS64 fast reboot frees IRQs and disables the PCI device.
- `ipr_halt_done(struct ipr_cmnd *ipr_cmd)` returns a shutdown-prepare command to its HRRQ free queue.
- `ipr_halt(struct notifier_block *nb, ulong event, void *buf)` is the reboot notifier callback. For restart/halt/poweroff events, it walks all adapters and, when commands are allowed, sends an `IPR_IOA_SHUTDOWN` command with `IPR_SHUTDOWN_PREPARE_FOR_NORMAL`.
- `ipr_init()` registers the reboot notifier and PCI driver; `ipr_exit()` unregisters both. `module_init()` and `module_exit()` bind those functions to module load/unload.
- Static data exported to kernel registration paths includes `ipr_pci_table`, `ipr_err_handler`, `ipr_driver`, and `ipr_notifier`.

## Control Flow

Probe starts at `ipr_probe()`. The first phase, `ipr_probe_ioa()`, allocates a SCSI host with driver-private `struct ipr_ioa_cfg`, zeroes it, resolves chip information from `dev_id`, derives SIS32/SIS64 settings and timeouts, and initializes base fields through `ipr_init_ioa_cfg()`. It then claims BAR regions, enables the PCI device, maps BAR0, initializes register pointers, sets an appropriate DMA mask, writes the PCI cache-line size, and performs a read plus `ipr_wait_for_pci_err_recovery()` to handle EEH/offline channel recovery.

Interrupt setup is staged. `pci_alloc_irq_vectors()` asks for between 1 and `ipr_number_of_msix` vectors with INTx always allowed and MSI/MSI-X only when the chip supports MSI. If INTx is selected, `clear_isr` is forced. If MSI/MSI-X is selected, `ipr_test_msi()` temporarily requests vector 0 and verifies that the adapter can deliver the test interrupt. `-EOPNOTSUPP` is treated as a nonfatal fallback: the allocated vectors are freed, `nvectors` becomes 1, and legacy interrupt clearing is enabled. Other MSI-test errors unwind probe.

After vector selection, `hrrq_num` is limited by allocated vector count, online CPU count, and `IPR_MAX_HRRQ_NUM`. The probe saves and sets PCI-X command register state, allocates adapter memory through `ipr_alloc_mem()`, saves PCI configuration state for future resets, inspects interrupt/status registers to decide whether a hard reset or unit-check handling is needed, masks and clears interrupts under `host_lock`, and requests the real IRQ handlers. Vector 0 uses `ipr_isr`; secondary MSI/MSI-X vectors use `ipr_isr_mhrrq`. Legacy INTx uses shared `pdev->irq` with `ipr_isr`.

The first-stage probe then chooses the reset implementation. Adapters flagged by `IPR_USE_PCI_WARM_RESET`, or first-revision `PCI_DEVICE_ID_IBM_OBSIDIAN_E`, use warm slot reset via `ipr_reset_slot_reset` and require an ordered reset workqueue. Other adapters use `ipr_reset_start_bist`. Successful adapters are inserted into the global `ipr_ioa_head` under `ipr_driver_lock`.

The second phase in `ipr_probe()` calls `ipr_probe_ioa_part2()`, which is defined before this chunk and starts initial IOA reset/enabling. Only after that does the code register with the SCSI mid-layer using `scsi_add_host()`, create trace, async error-log, and dump sysfs files, enable scanning, schedule the worker, initialize polling on secondary HRRQs for SIS64 multi-vector adapters, and call `scsi_scan_host()`. Each failure after `ipr_probe_ioa()` unwinds the subset already created and then calls `__ipr_remove()`.

Removal reverses the lifecycle. `ipr_remove()` removes sysfs files and the SCSI host first, preventing new user/SCSI activity, then `__ipr_remove()` waits for any reset/reload to finish. It sets `removing_ioa` on all active HRRQs under their locks, executes a write memory barrier, starts normal IOA bringdown, waits for reset/reload completion, flushes regular and reset work, detaches the adapter from `ipr_ioa_head`, and calls `ipr_free_all_resources()`.

Shutdown is similar to remove but tailored for system shutdown/reboot. `ipr_shutdown()` disables polling on secondary queues, waits out reset/reload, chooses `IPR_SHUTDOWN_QUIESCE` for SIS64 fast reboot when `ipr_fast_reboot` and `SYSTEM_RESTART` are active, otherwise uses `IPR_SHUTDOWN_NORMAL`, initiates bringdown, waits for completion, and for that fast-reboot path releases IRQs and disables the PCI device.

The reboot notifier runs before or during system restart/halt/poweroff. `ipr_halt()` holds `ipr_driver_lock`, iterates `ipr_ioa_head`, and for each eligible adapter sends a best-effort shutdown-prepare IOA command under `host_lock`. It skips unsupported notifier events, adapters whose initial HRRQ does not allow commands, and SIS64 adapters on fast reboot.

## State And Data Effects

- `ioa_cfg->vectors_info[*].desc`, `nvectors`, `hrrq_num`, `iopoll_weight`, `msi_received`, `clear_isr`, and HRRQ IRQ/polling fields are configured by the interrupt setup path.
- `ioa_cfg->sis64`, `chip_cfg`, `ipr_chip`, `max_cmds`, `transop_timeout`, `revid`, `hdw_dma_regs`, `hdw_dma_regs_pci`, `ioa_mailbox`, and `regs` are initialized during first-stage probe from PCI ID, chip tables, BAR mapping, and register offsets.
- `ioa_cfg->needs_hard_reset`, `needs_warm_reset`, `ioa_unit_checked`, and `reset` are set based on adapter status registers, boot `reset_devices`, PCI ID driver flags, and revision-specific quirks.
- `ioa_cfg->in_ioa_bringdown`, `reset_retries`, and `sdt_state` are modified when bringdown starts. `WAIT_FOR_DUMP` is temporarily converted to `ABORT_DUMP` and restored in `__ipr_remove()` if still in that state.
- `ioa_cfg->hrrq[i].removing_ioa` is set during removal, while `irq_poll` instances for HRRQs 1..`hrrq_num - 1` are initialized during probe and disabled during shutdown.
- The global `ipr_ioa_head` list is appended to at the end of `ipr_probe_ioa()` and deleted in `__ipr_remove()`, always under `ipr_driver_lock`. `ipr_halt()` reads the same list under that lock.
- PCI/device state changes include requesting/releasing regions, enabling/disabling the device, setting bus master, saving/restoring PCI config state indirectly through reset paths, allocating/freeing IRQ vectors, requesting/freeing IRQs, mapping/unmapping BAR0, setting DMA masks, and writing the cache-line-size config byte.
- Hardware MMIO side effects include masking/clearing interrupts, issuing an IO debug acknowledge to test MSI, reading interrupt/uproc status to classify reset needs, and sending IOA shutdown commands in shutdown and reboot-notifier paths.
- SCSI/sysfs state changes include `scsi_add_host()`, `scsi_remove_host()`, `scsi_scan_host()`, and creation/removal of trace, dump, and async error-log sysfs files under the SCSI host kobject.

## Dependencies

- Linux PCI APIs: `pci_request_regions()`, `pci_enable_device()`, `pci_ioremap_bar()`, `pci_alloc_irq_vectors()`, `pci_irq_vector()`, `pci_free_irq_vectors()`, `pci_set_master()`, `pci_channel_offline()`, `pci_save_state()`, `pci_disable_device()`, `pci_release_regions()`, `pci_register_driver()`, `pci_unregister_driver()`, and PCI error-handler registration.
- Linux IRQ APIs: `request_irq()`, `free_irq()`, MSI/MSI-X state fields on `struct pci_dev`, `IRQF_SHARED`, and `irq_poll_init()`/`irq_poll_disable()`.
- Linux SCSI APIs: `scsi_host_alloc()`, `scsi_host_put()`, `scsi_add_host()`, `scsi_remove_host()`, `scsi_scan_host()`, and the earlier `driver_template`.
- Linux synchronization/work APIs: spin locks, wait queues, `wait_event()`/`wait_event_timeout()`, `wake_up()`, `wmb()`, `schedule_work()`, `flush_work()`, ordered workqueues, and reboot notifiers.
- Earlier local helpers used but not defined in this chunk include `ipr_wait_for_pci_err_recovery()` beginning just before the chunk, `ipr_get_chip_info()`, `ipr_init_ioa_cfg()`, `ipr_init_regs()`, `ipr_mask_and_clear_interrupts()`, `ipr_save_pcix_cmd_reg()`, `ipr_set_pcix_cmd_reg()`, `ipr_alloc_mem()`, `ipr_free_mem()`, `ipr_free_irqs()`, `ipr_free_all_resources()`, `ipr_probe_ioa_part2()`, reset functions, interrupt handlers, `ipr_iopoll()`, sysfs trace/dump helpers, `ipr_get_free_ipr_cmnd()`, `ipr_do_req()`, and `ipr_timeout()`.
- Core data structures come from `ipr.h`: `struct ipr_ioa_cfg`, `struct ipr_hrr_queue`, `struct ipr_chip_t`, `struct ipr_chip_cfg_t`, `struct ipr_interrupts`, `enum ipr_shutdown_type`, and many `IPR_*` constants.
- Global module parameters and tables used here include `ipr_number_of_msix`, `ipr_fast_reboot`, `ipr_transop_timeout`, `ipr_debug`, `ipr_ioa_head`, `ipr_driver_lock`, `ipr_chip`, and `ipr_chip_cfg`.

## Risks And Invariants

- The probe unwind labels are tightly ordered. Cleanup assumes which resources have been acquired: memory allocation failure paths call `ipr_free_mem()` only after `ipr_alloc_mem()`, IRQ vector paths call `pci_free_irq_vectors()` after vector allocation, and BAR mapping is undone only after `pci_ioremap_bar()` succeeds.
- `ipr_request_other_msi_irqs()` frees only secondary vectors already requested on its own failure. If vector 0 was requested before the call, the caller must free vector 0 via later cleanup; `ipr_probe_ioa()` does that through `cleanup_nolog` and later resource freeing.
- MSI fallback after `ipr_test_msi()` frees PCI IRQ vectors and sets `nvectors = 1`, but does not call `pci_alloc_irq_vectors()` again for legacy INTx in this visible code. Correctness depends on kernel PCI IRQ-vector semantics and/or surrounding assumptions that `pci_irq_vector(pdev, 0)`/`pdev->irq` remain usable after this fallback.
- `name_msi_vectors()` passes `sizeof(desc) - 1` to `snprintf()` and then writes a NUL at `strlen(desc)`. This is redundant but keeps the string terminated; it also means the formatted string may use one fewer byte than the buffer could hold.
- Locking order is important: adapter state and HRRQ command/polling flags are protected by `host_lock` and per-HRRQ locks, while global adapter list membership is protected by `ipr_driver_lock`. `ipr_halt()` nests `host_lock` inside `ipr_driver_lock`.
- Waits around `in_reset_reload` intentionally drop `host_lock` before sleeping. Any refactor must preserve that pattern to avoid sleeping while holding the spinlock.
- `wmb()` after setting `removing_ioa` makes removal state visible before bringdown proceeds. This matters because IRQ and completion paths outside the chunk inspect HRRQ flags.
- `__ipr_remove()` reinitializes `used_res_q` after flushing work but before final resource freeing. That can hide pending resource entries from later cleanup code if earlier queues still mattered; the intended invariant appears to be that SCSI host removal and work flushing have stopped users first.
- `ipr_halt()` queues asynchronous shutdown-prepare commands and immediately returns; it does not wait for completions. Its safety depends on the reboot notifier's best-effort semantics and `ipr_halt_done()` returning the command to the free queue if completion occurs.
- The `ipr_pci_table` driver-data flags feed directly into timeout and reset decisions. Adding/removing device IDs or flag bits can alter reset style, shutdown behavior, and timeout length for a hardware family.
- Fast reboot intentionally skips full shutdown for SIS64 in both `ipr_halt()` and `ipr_shutdown()`. That trades adapter quiesce behavior for reboot speed and must stay coordinated with reset/recovery code outside this chunk.

## Unresolved Cross-Chunk References

- The chunk starts at line 9238 inside `ipr_wait_for_pci_err_recovery()`. Its function header and the first half of its EEH/offline-channel wait logic are in the previous chunk.
- PCI error callbacks referenced by `ipr_err_handler` are outside or partly outside this range: `ipr_pci_error_detected()`, `ipr_pci_mmio_enabled()`, and `ipr_pci_slot_reset()` are defined earlier.
- The actual reset state machine called by `ipr_initiate_ioa_bringdown()`, `ipr_probe_ioa_part2()`, and selected `ioa_cfg->reset` handlers is defined earlier and determines when `reset_wait_q` is woken and `in_reset_reload` clears.
- Interrupt handlers `ipr_isr`, `ipr_isr_mhrrq`, and poll handler `ipr_iopoll` are outside the chunk; their expectations for HRRQ cookies, `removing_ioa`, `allow_cmds`, and `clear_isr` are visible only through call sites here.
- Resource allocation/free helpers are defined earlier. This chunk relies on `ipr_alloc_mem()`, `ipr_free_mem()`, `ipr_free_irqs()`, and `ipr_free_all_resources()` to match the acquisition order in `ipr_probe_ioa()` and removal.
- Sysfs trace/dump and async error-log objects are referenced but not defined here: `ipr_trace_attr`, `ipr_dump_attr`, `ipr_ioa_async_err_log`, and their create/remove helpers.
- The SCSI host template `driver_template` and its callbacks are earlier; this chunk only allocates/registers/scans the host.
- `ipr_chip` and `ipr_chip_cfg` tables are earlier, while this chunk's `ipr_pci_table` supplies the PCI match IDs and driver-data flags that must remain consistent with those chip tables.
- Module parameters such as `ipr_number_of_msix`, `ipr_fast_reboot`, `ipr_transop_timeout`, `ipr_debug`, and `reset_devices` are declared outside this range but directly alter control flow in this chunk.

