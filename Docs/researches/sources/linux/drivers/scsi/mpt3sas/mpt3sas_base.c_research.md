# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_base.c

## Purpose

`mpt3sas_base.c` is the common hardware-facing base layer for Fusion MPT SAS/SATA/NVMe controllers. It maps PCI resources, negotiates DMA and interrupt modes, handshakes with firmware, allocates request/reply/SGL memory pools, posts request descriptors, processes reply descriptors, handles asynchronous firmware events, and drives controller reset/recovery. Upper layers use this file as the adapter lifecycle and message transport substrate rather than directly touching doorbell registers, reply queues, SMID allocation, or IOC init/reset sequencing.

The file also contains hardware-family special cases: SAS2 versus SAS3/SAS3.5 MPI versions, IEEE versus MPI SGL formats, NVMe PRP construction, Aero/Sea performance modes, high-IOPS queues, io_uring poll queues, WarpDrive registers, mCPU endpoint BAR0 cloning, RDPQ array mode, trigger pages, and vendor-specific ATTO/Intel/Dell/Cisco/HP branding/config handling.

## Important APIs and Data Structures

- Module parameters tune base behavior: `max_queue_depth`, `max_sgl_entries`, `msix_disable`, `smp_affinity_enable`, `max_msix_vectors`, `irqpoll_weight`, `mpt3sas_fwfault_debug`, `perf_mode`, and `poll_queues`.
- `mpt_callbacks[MPT_MAX_CALLBACKS]` is the global reply-completion callback table. `mpt3sas_base_register_callback_handler()`, `mpt3sas_base_release_callback_handler()`, and `mpt3sas_base_initialize_callback_handler()` allocate and clear callback slots used by reply dispatch.
- `struct MPT3SAS_ADAPTER *ioc` is the central state object. This file fills or consumes fields for PCI device access, MMIO registers, firmware facts/pages, request/reply queues, DMA pools, callback indexes, command-status blocks, reset flags, queue depths, MSI-X layout, event masks, and feature capability flags.
- Request identity is managed through SMIDs. SCSI I/O SMIDs are derived from blk-mq tags in `mpt3sas_base_get_smid_scsiio()`, while high-priority and internal SMIDs come from `hpr_free_list` and `internal_free_list` via `mpt3sas_base_get_smid_hpr()` and `mpt3sas_base_get_smid()`. `mpt3sas_base_free_smid()` returns high-priority/internal trackers to lists and clears SCSI trackers with `mpt3sas_base_clear_st()`.
- `struct adapter_reply_queue` represents a firmware reply descriptor post queue tied to either an IRQ/MSI-X vector or an io_uring poll queue. It carries `reply_post_free`, `reply_post_host_index`, `busy`, `irqpoll`, `msix_index`, and poll/IRQ state.
- DMA-backed pools include request frames, sense buffers, reply frames, reply-free queues, reply-post descriptor queues, optional RDPQ array entries, chain buffers, PCIe/NVMe PRP buffers, and a config-page buffer. `_base_allocate_memory_pools()` sizes and allocates these; `_base_release_memory_pools()` releases them.
- SGL construction APIs are selected at attach time. MPI2 controllers use `_base_build_sg_scmd()`, `_base_build_sg()`, and `_base_build_zero_len_sge()`. MPI2.5/MPI2.6 controllers use IEEE variants `_base_build_sg_scmd_ieee()`, `_base_build_sg_ieee()`, `_base_build_zero_len_sge_ieee()`, plus `_base_build_nvme_prp()` for NVMe encapsulated requests.
- Request-posting function pointers are selected for atomic descriptors, standard descriptors, or mCPU endpoint cloning: `_base_put_smid_default*`, `_base_put_smid_scsi_io*`, `_base_put_smid_fast_path*`, `_base_put_smid_hi_priority*`, and `mpt3sas_base_put_smid_nvme_encap()`.

## Control Flow

Attach begins in `mpt3sas_base_attach()`. It allocates CPU-to-MSI-X tables, chooses register read helpers, maps PCI resources with `mpt3sas_base_map_resources()`, gets IOC facts, selects SGL and request-posting function pointers by MPI version and capability, makes the IOC ready, reads port facts, allocates all memory pools, initializes IRQ polling and command-status blocks, builds the initial firmware event mask, and calls `_base_make_ioc_operational()`.

Resource mapping first enables PCI memory, requests BARs, configures DMA masks in `_base_config_dma_addressing()`, ioremaps the controller register block, masks interrupts, fetches IOC facts, enables MSI-X or falls back to legacy INTx in `_base_enable_msix()`, and sets up reply-post host index register mappings for combined reply queues or WarpDrive.

Operational startup in `_base_make_ioc_operational()` clears delayed lists, rebuilds SMID free lists, initializes reply-free and reply-post queues, sends IOC Init by doorbell handshake through `_base_send_ioc_init()`, initializes firmware host indexes, unmasks interrupts, optionally displays firmware package version, reads static config pages, sends event notification, determines whether discovery should be waited on, and sends synchronous port enable during reset recovery.

The normal I/O completion path enters `_base_interrupt()` or `mpt3sas_blk_mq_poll()`, both of which call `_base_process_reply_queue()`. That function consumes reply descriptors, derives the SMID and descriptor type, locates the callback index with `_base_get_cb_idx()`, invokes the registered callback, returns reply frames to the reply-free queue, advances the reply-post host index, and schedules `irq_poll` if a threshold batch has been reached. Address-reply descriptors with `smid == 0` are firmware async events handled by `_base_async_event()`, which may send or defer an event ACK and forwards the event to SCSI-host and control callbacks.

Internal firmware commands follow a common pattern: take the command mutex, wait for the IOC to be operational, allocate an internal SMID, fill a message frame, initialize completion state, post with `ioc->put_smid_default()`, wait for completion, copy a valid reply if present, and issue hard reset on timeout when required. Examples include `mpt3sas_base_sas_iounit_control()`, `mpt3sas_base_scsi_enclosure_processor()`, `_base_event_notification()`, `_base_display_fwpkg_version()`, and `_base_sync_drv_fw_timestamp()`.

Reset and recovery are coordinated by watchdog work and explicit hard reset. `_base_fault_reset_work()` polls firmware state, handles non-operational and coredump states, removes dead controllers after repeated non-operational polls, pauses mq polling, clears outstanding commands, and issues hard reset when needed. `mpt3sas_base_hard_reset_handler()` serializes reset, marks `shost_recovery`, calls pre-reset callbacks, waits for commands, masks interrupts, pauses mq polling, makes the IOC ready, clears outstanding base/SCSI/control commands, refreshes IOC facts, checks fact changes after firmware update, makes the IOC operational again, calls reset-done callbacks, resumes polling, and triggers diagnostic capture if configured.

Detach in `mpt3sas_base_detach()` stops the watchdog, frees controller resources, releases DMA pools, frees enclosure and tracking lists, clears PCI drvdata, and frees per-command reply/sense buffers and adapter bitmaps.

## Dependencies

- Linux PCI, DMA, interrupt, workqueue, kthread, blk-mq, SCSI mid-layer, scatterlist, atomic, spinlock, mutex, completion, and IO memory APIs are used throughout.
- MPI wire structures and constants such as `Mpi2IOCInitRequest_t`, `Mpi2SCSIIORequest_t`, `Mpi25SCSIIORequest_t`, `Mpi26NVMeEncapsulatedRequest_t`, reply descriptors, event replies, config pages, IOC states, and SGE flags are required from included driver headers.
- The local header `mpt3sas_base.h` supplies adapter structures, helper macros, function prototypes, debug-print wrappers, capability definitions, and command-status types.
- Cross-module calls are made to config-page helpers (`mpt3sas_config_get_*`, `mpt3sas_config_set_*`, and driver-trigger update helpers), SCSI-host helpers (`mpt3sas_scsih_*` callbacks, lookup, event, reset, and clear functions), control helpers (`mpt3sas_ctl_*` callbacks and ioctl clearing), diagnostic trigger helpers (`mpt3sas_trigger_*`), and fault/coredump print helpers.
- Firmware behavior is a hard dependency: doorbell handshake protocol, request/reply descriptor queues, IOC Init fields, RDPQ rules, MSI-X index semantics, coredump/fault state transitions, and config-page layout must match the controller generation.

## Integration Points

- Probe/attach and remove/detach paths integrate through `mpt3sas_base_attach()`, `mpt3sas_base_detach()`, `mpt3sas_base_map_resources()`, and `mpt3sas_base_free_resources()`.
- The SCSI command path receives SMIDs from `mpt3sas_base_get_smid_scsiio()`, builds SGLs through `ioc->build_sg_scmd`, posts requests through `ioc->put_smid_scsi_io` or fast-path variants, and gets completion through callbacks registered in `mpt_callbacks`.
- Task management, config, transport, control, and SCSI-host internal commands share the internal/high-priority SMID queues and the command-status/completion blocks initialized here.
- Interrupt routing integrates with PCI MSI-X allocation, IRQ affinity hints, optional irq_poll batching, combined reply queue registers, io_uring poll queues, and legacy INTx fallback.
- Firmware event delivery integrates with SCSI-host and control modules through `_base_async_event()`, `mpt3sas_scsih_event_callback()`, and `mpt3sas_ctl_event_callback()`. Applications or other modules can request additional events through `mpt3sas_base_validate_event_type()`.
- Reset sequencing integrates with SCSI-host and control reset callbacks, diagnostic trigger capture, PCI error recovery flags, firmware-update fact checking, dead-controller removal, and mq polling pause/resume.
- Config-page handling integrates with manufacturing, BIOS, IOUnit, IOC, SAS, PCIe, and driver trigger pages to derive queue depths, branding, discovery behavior, performance mode, time sync, task management policy, and diagnostic triggers.

## Risks

- This file is concurrency-heavy. Reply queues use atomics, IRQ handlers, irq_poll, blk-mq polling, and reset paths; incorrect busy/pause/index handling can double-complete I/O or lose completions.
- SMID lifecycle must stay exact. Leaking or prematurely freeing a SMID can corrupt callback routing, chain-buffer reuse, command completion, or blk-mq tag lookup.
- DMA allocation has multiple retry and fallback paths. RDPQ pools and reply-free arrays must satisfy 4GB boundary constraints; failures can switch to 32-bit coherent DMA or reduce queue depth. Mistakes here can cause firmware DMA faults.
- Doorbell handshakes and reset waits depend on firmware state transitions and timeouts. Bad ordering around mask/unmask, coredump waits, or diagnostic reset can leave the controller wedged or remove a recoverable device.
- MSI-X queue assignment is sensitive to controller capabilities, CPU count, high-IOPS queues, poll queues, affinity, and combined reply queue mode. Off-by-one errors around `iopoll_q_start_index`, `reply_queue_count`, or high-IOPS offsets can route replies to the wrong queue.
- SGL and NVMe PRP building touches DMA-mapped scatterlists and page-boundary rules. The code has separate MPI, IEEE, PRP, mCPU-cloned, and config-buffer cases; length, chain-offset, endian, or DMA-direction errors can produce data corruption.
- The mCPU endpoint BAR0 clone path rewrites SGE addresses into BAR0 space and warns about 32-bit address limits. It is especially sensitive to assumptions about PCI memory offsets and buffer sizing.
- Firmware feature negotiation affects later behavior. IOC facts, manufacturing pages, trigger-page support, RDPQ capability, and max device handles can change after firmware updates; `_base_check_ioc_facts_changes()` only handles some increases and reports reboot-required cases for unsupported changes.
- Some failure paths intentionally panic or halt firmware under debug/firmware-update conditions. These are appropriate for low-level driver recovery but high risk for broad changes.

## Test and Build Signals

- Build signals are kernel-driver compile coverage for this file with the mpt3sas configuration enabled. Important compiler coverage includes both MPI2 and MPI2.5/MPI2.6 paths, 32-bit versus 64-bit `writeq`, atomic descriptor support, and optional NVMe/PCIe support.
- Static warning signals should focus on DMA address truncation, endian conversions, pointer arithmetic on IO memory, unchecked allocation cleanup, integer overflow in queue sizing, and lock ordering around reset, IRQ, and command mutexes.
- Runtime attach signals include successful PCI BAR mapping, DMA mask selection log, IOC facts retrieval, MSI-X or IO-APIC enablement, queue-depth/SGL allocation logs, IOC Init success, static config-page reads, event notification success, and port enable/discovery success.
- Runtime I/O signals include reply descriptor processing, callback dispatch, reply-free queue recycling, IRQ-poll threshold behavior, blk-mq poll queue pause/resume, and absence of duplicate or missing completions during reset.
- Recovery signals include watchdog polling, coredump wait completion or timeout, diagnostic reset success, hard reset success, outstanding command completion with `MPT3_CMD_RESET`, restored IOC operational state, and reset-done callbacks.
- Hardware matrix testing should cover SAS2, SAS3, and SAS3.5 controllers; MSI-X enabled/disabled; combined reply queue and RDPQ array modes; high-IOPS/performance modes; io_uring poll queues; NVMe devices needing PRP lists; large SG lists needing chains; firmware fault/coredump; and online firmware update where IOC facts may change.
