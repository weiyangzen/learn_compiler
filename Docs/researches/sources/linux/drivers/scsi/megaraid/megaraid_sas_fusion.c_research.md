# Research: sources/linux/drivers/scsi/megaraid/megaraid_sas_fusion.c

## Purpose

`megaraid_sas_fusion.c` is the Fusion-generation MegaRAID controller implementation. It initializes Fusion firmware queues, allocates request/reply/SGL/sense resources, builds MPI2/MegaRAID I/O frames from SCSI commands, posts commands to hardware, completes reply descriptors, handles MFI passthrough DCMDs, performs task management, and drives online controller reset and crash-dump recovery.

## Important APIs And Data Structures

- `megasas_instance_template_fusion` exports the Fusion operations table: interrupt enable/disable/clear, firmware status read, adapter reset, ISR/tasklet, adapter initialization, SCSI command build/issue, and DCMD issue.
- `struct fusion_context` is the central per-controller state defined in the header and owned here: command list, request frames, request descriptors, reply queues/RDPQ trackers, RAID maps, JBOD sequence maps, load-balance data, stream detection, IOC init frame, and feature flags.
- `megasas_init_adapter_fusion()` performs probe-time setup: reads firmware queue capabilities, configures queue sizes, allocates MFI and Fusion commands, runs IOC init, fetches controller info, allocates RAID maps, and starts initial map sync.
- `megasas_ioc_init_fusion()` builds and posts the IOC Init frame, advertises driver capabilities, configures reply queue mode, sense high address, request frame base, MSI-X count, system UUID, and detects atomic descriptor support on newer adapters.
- `megasas_build_and_issue_cmd_fusion()` is the SCSI queue entry. It enforces LD I/O and firmware outstanding limits, retrieves the tag-indexed Fusion command, builds the I/O frame, optionally prepares a paired RAID-1 FP write command, and posts descriptors.
- `megasas_build_io_fusion()` dispatches to LD read/write, LD non-read/write, system-PD read/write, or system-PD non-read/write builders, then maps DMA SGLs and fills common SCSI I/O fields.
- `complete_cmd_fusion()` consumes reply descriptors, maps firmware status to SCSI status, handles task-management completions, completes MFI passthroughs, updates RAID-1 load-balance counters, returns command frames, unmaps DMA, and advances reply queue host indexes.
- `megasas_reset_fusion()` is the main online controller reset flow, including outstanding command drain, command return, hardware reset, IOC reinit, management command refire, map/JBOD resync, stream detection reset, target property refresh, and HBA kill on failure.

## Control Flow

Initialization begins with `megasas_alloc_fusion_context()`, which allocates `fusion_context`, uneven-span lookup memory, and optional RAID-1 load-balance memory. `megasas_init_adapter_fusion()` then reads firmware command depth, calculates request/reply frame sizes in `megasas_configure_queue_sizes()`, derives maximum SGE counts, initializes reply indexes and polling state, allocates an IOC init frame, allocates legacy MFI commands, and allocates Fusion command resources.

Fusion command allocation is layered. `megasas_alloc_request_fusion()` creates the request frame pool and request descriptor block, shrinking firmware queue depth if allocation fails. `megasas_alloc_reply_fusion()` allocates contiguous reply queues for non-RDPQ mode, while `megasas_alloc_rdpq_fusion()` allocates groups of reply queues and an RDPQ array for RDPQ mode. `megasas_alloc_cmdlist_fusion()` creates `megasas_cmd_fusion` objects, and `megasas_create_sg_sense_fusion()` allocates SG chain frames plus a shared sense buffer. Several allocations enforce same-4GB DMA-region constraints required by the hardware.

After allocation, `megasas_ioc_init_fusion()` posts an IOC Init command through the MFI path using a 64-bit descriptor. It disables interrupts, waits for the doorbell to clear, writes the descriptor, polls for completion, and fails initialization if firmware rejects the command. Successful initialization continues by reading controller info, allocating double-buffered RAID maps, fetching map info, validating it through `MR_ValidateMapInfo()`, and posting a pending map-sync DCMD.

SCSI I/O enters through `megasas_build_and_issue_cmd_fusion()`. The command tag indexes `fusion->cmd_list`; the command builder copies the CDB, decides the command type, and fills either LD or system-PD frames. LD read/write commands call `MR_BuildRaidContext()` from `megaraid_sas_fp.c` to decide fast path, region locking, physical handle, physical LBA, and RAID context. System PD commands use JBOD sequence maps when supported. Common code maps SGLs, builds NVMe PRPs for eligible fast-path NVMe I/O, sets SGE counts, direction flags, sense address, and command-private backpointers. The request descriptor is then posted with either 32-bit atomic descriptor write or 64-bit queue-port writes.

Completions arrive through MSI/MSI-X ISR, tasklet, block-mq poll, or IRQ poll. All paths call `complete_cmd_fusion()`, which walks the selected reply descriptor queue from `fusion->last_reply_idx[MSIxIndex]` until it reaches an unused descriptor. It handles task-management completions by completing a wait object, FP/LD SCSI I/O by mapping status and calling `scsi_done()`, and passthrough commands by completing or returning the paired MFI command. It writes the reply post host index periodically and after batches.

Reset handling starts by serializing on `reset_mutex`, marking reset flags, disabling interrupts, synchronizing IRQs, and polling outstanding commands. If commands remain or firmware faults, it returns outstanding SCSI commands to the OS, attempts adapter reset and firmware ready transition, resets reply descriptors, reruns IOC Init, refires eligible management commands, refreshes RAID/JBOD maps, clears stream detection state, reenables interrupts/irqpoll, and restores operational state. If reset cannot complete, it kills the adapter.

## Dependencies

This file depends heavily on Linux PCI, DMA pool/coherent allocation, workqueue, timer, IRQ poll, blk-mq poll, SCSI mid-layer, DMI, vmalloc, atomics, mutexes, and memory barriers. It includes `megaraid_sas_fusion.h` for MPI2/Fusion frame formats and `megaraid_sas.h` for the broader MegaRAID instance, command, constants, management, reset, and device-private contracts.

It calls many external/shared driver functions not implemented in this file, including MFI command allocation/completion, controller info fetching, target property fetching, JBOD map setup, crash dump parameter setup, queue depth restoration, SCSI command classification, and HBA kill logic.

## Integration Points

- Fast-path geometry and map APIs come from `megaraid_sas_fp.c`: `MR_ValidateMapInfo()`, `MR_BuildRaidContext()`, `MR_LdRaidGet()`, `MR_TargetIdToLdGet()`, `MR_GetLDTgtId()`, `MR_LdSpanArrayGet()`, `MR_ArPdGet()`, `MR_PdDevHandleGet()`, and `get_updated_dev_handle()`.
- `megaraid_sas_fusion.h` defines every frame and context layout used for DMA-visible messages, including `MPI2_RAID_SCSI_IO_REQUEST`, request/reply descriptors, `RAID_CONTEXT`/`RAID_CONTEXT_G35`, map structures, task-management frames, and `fusion_context`.
- The SCSI mid-layer integrates through `scsi_cmnd`, request tags, `scsi_dma_map()/scsi_dma_unmap()`, `scsi_done()`, abort, target reset, and blk-mq poll callbacks.
- Firmware integration occurs through doorbell/status registers, inbound queue ports, reply post host index registers, IOC Init, DCMDs for LD maps/JBOD maps, MFI passthrough, and task management.
- Reset and crash-dump paths integrate with watchdog workqueues, SR-IOV heartbeat state, peer-instance MPIO logic, and management command refire.

## Risks

- DMA allocation and queue sizing are tightly coupled to firmware limits and 4GB-region constraints. A missed cleanup path or stale pointer after retry allocation can leak memory or leave invalid DMA state.
- Reply processing relies on `SMID - 1` indexing into `fusion->cmd_list`; corrupted reply descriptors or invalid SMIDs would be dangerous unless firmware is trusted.
- RAID-1 FP writes use paired command frames and peer SMIDs. Completion must wait for both halves and return both frames exactly once; reset also has to clean the extra Ventura command range.
- Reset recovery has many state transitions and cross-subsystem side effects. Races with interrupts, poll queues, pending management commands, map updates, and SR-IOV heartbeat are the main behavioral risk.
- `megasas_issue_tm()` unlocks and relocks `reset_mutex` around timeout-triggered reset; callers must account for state changes across that window.
- NVMe PRP construction manually walks SG entries and page boundaries. Incorrect page size, SG length assumptions, or chain frame sizing could corrupt PRP lists.
- Several code paths continue with degraded optional features, such as missing load-balance memory, while others fail initialization. Tests need to cover both fail-open and fail-closed behavior.

## Test And Build Signals

- Build signals include successful compilation of Fusion template callbacks, no struct offset or endian warnings, no DMA API misuse warnings, and no missing prototypes for cross-file fast-path APIs.
- Probe/runtime success signals include IOC Init success, firmware command depth logging, performance mode logging, successful controller info fetch, RAID map validation, and map sync command posting.
- I/O test signals should cover LD fast path, LD firmware path, non-read/write LD commands, system PD/JBOD fast path and firmware path, NVMe PRP generation, large chained SGLs, RAID-1 read load balancing, and RAID-1 FP paired writes.
- Completion tests should exercise MSI-X, shared interrupt, IRQ poll, and blk-mq poll paths, including status mapping for OK, check condition, config sequence mismatch, device not found, and partial transfer residuals.
- Recovery tests should cover I/O timeout reset, firmware fault reset, crash dump collection, SR-IOV heartbeat timeout conversion, pending MFI command refire/return, map resync, and failure-to-reset HBA kill.
