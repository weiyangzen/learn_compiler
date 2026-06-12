# Research: sources/linux/drivers/nvme/host/pci.c

## Purpose

`pci.c` implements the Linux NVMe host PCIe transport driver. It binds PCI storage express devices, initializes an `nvme_ctrl`, maps BAR registers, creates admin and I/O queues, submits blk-mq requests through NVMe SQ/CQ rings, handles interrupts and polled completions, manages reset/shutdown/suspend/error recovery, and exposes PCI-specific controller attributes such as CMB and HMB state.

## Important APIs/Data Structures

- Module parameters tune transport behavior: `use_threaded_interrupts`, `use_cmb_sqes`, `max_host_mem_size_mb`, `sgl_threshold`, `io_queue_depth`, dynamic `quirks`, `write_queues`, `poll_queues`, and `noacpi`.
- `struct nvme_dev` is the PCI function container. It owns the embedded `struct nvme_ctrl`, queue array, blk-mq tag sets, BAR/doorbell mapping, CMB/HMB state, DMA descriptor pools, IRQ counts, queue layout, shutdown lock, and shadow doorbell buffers.
- `struct nvme_queue` represents one admin or I/O queue pair. It tracks SQ/CQ memory, DMA addresses, doorbells, queue indices, phase/head/tail state, IRQ vector, flags such as `NVMEQ_ENABLED`, `NVMEQ_SQ_CMB`, `NVMEQ_DELETE_ERROR`, and `NVMEQ_POLLED`, and delete completion state.
- `struct nvme_iod` is the per-request PDU for PCI I/O. It embeds `struct nvme_request` and the command, tracks PRP/SGL descriptor allocations, DMA vector mappings, metadata mappings, total lengths, and flags such as aborted, P2P/MMIO, single segment, small descriptor, and single metadata segment.
- `nvme_mq_admin_ops` and `nvme_mq_ops` connect this transport to blk-mq. Key callbacks are `queue_rq`, `queue_rqs`, `complete`, `commit_rqs`, `init_hctx`, `init_request`, `map_queues`, `timeout`, and `poll`.
- `nvme_pci_ctrl_ops` connects this driver to the NVMe core with PCI register accessors, async event submission, subsystem reset, free path, sysfs groups, address reporting, P2PDMA support, device info printing, and virtual boundary decisions.
- `nvme_driver` is the PCI driver with probe/remove/shutdown, SR-IOV, PCI error handlers, optional PM ops, and an extensive PCI ID table carrying static quirk bits.

## Control Flow

Probe begins in `nvme_probe()`: allocate `nvme_dev`, initialize the core controller, map PCI BAR resources, allocate the request DMA-vector mempool, enable the PCI controller/admin queue, allocate the admin tag set, move the controller to `NVME_CTRL_CONNECTING`, finish core initialization, allocate doorbell buffers and HMB, set up I/O queues, allocate the I/O tag set if queues exist, set shadow doorbells, move to `NVME_CTRL_LIVE`, then start the controller and scan.

The request hot path starts at `nvme_queue_rq()` or batched `nvme_queue_rqs()`. The driver checks queue/controller readiness, builds an NVMe command with `nvme_setup_cmd()`, maps data through `nvme_map_data()` using PRP or SGL descriptors, optionally maps integrity metadata, starts the request, copies the command into the SQ, and rings the SQ doorbell through MMIO or shadow doorbell event-index logic. Batched submission groups requests by hardware queue and rings once.

Completion flow is driven by `nvme_irq()`, `nvme_poll()`, and `nvme_poll_cq()`. The driver checks the CQ phase bit, uses `dma_rmb()` before reading a valid CQE, handles AEN completions specially, looks up normal requests by command ID, completes directly or batches, unmaps metadata/data in `nvme_pci_unmap_rq()`, and rings the CQ head doorbell.

Queue lifecycle is split between admin and I/O setup. `nvme_pci_configure_admin_queue()` maps the doorbell BAR space, disables any inherited controller state, allocates queue 0, writes AQA/ASQ/ACQ, enables the controller, initializes queue state, and requests the admin IRQ. `nvme_setup_io_queues()` negotiates queue count, sizes the BAR and IRQ vectors, handles write/read/poll queue partitioning, requests admin IRQ again after vector reallocation, creates I/O SQ/CQ pairs, and updates blk-mq queue maps.

Reset and error recovery converge on `nvme_reset_work()` or the timeout path. Timeouts first poll for missed completions, then abort eligible I/O commands, and finally disable and schedule reset for repeated/admin/fatal failures. `nvme_dev_disable()` quiesces queues, deletes I/O queues when possible, disables the controller, frees IRQs, reaps pending CQEs, and cancels tag sets. Remove and shutdown use the same teardown pieces with stronger terminal-state handling.

## Dependencies

- Linux PCI, IRQ, DMA, mempool, blk-mq, blk-integrity, PM, DMI/ACPI, P2PDMA, and IO mapping APIs.
- NVMe core declarations from `nvme.h`, including controller state machine, command setup/cleanup, queue count negotiation, admin feature helpers, namespace management, async events, reset scheduling, and quirk definitions.
- `trace.h` for NVMe submission/completion tracing.
- Kernel build config influences behavior through `CONFIG_PM_SLEEP`; module parameters and PCI ID quirks alter runtime decisions.

## Integration Points

- PCI bus integration is via `pci_register_driver()` and `nvme_id_table`, with static and dynamic quirk selection.
- NVMe core integration is via `nvme_init_ctrl()`, `nvme_add_ctrl()`, `nvme_init_ctrl_finish()`, `nvme_start_ctrl()`, `nvme_uninit_ctrl()`, and `nvme_ctrl_ops`.
- Block layer integration is via blk-mq tag sets and request callbacks.
- Sysfs integration uses shared `nvme_dev_attrs_group` plus PCI-specific CMB/HMB attributes in `nvme_pci_dev_attr_groups`.
- Power management uses optional `dev_pm_ops` for suspend/resume/freeze/thaw/poweroff/restore, deciding between host-managed power states and full controller disable.
- PCI AER/slot reset integration uses `pci_error_handlers` to quiesce on frozen channels and schedule reset after slot recovery.

## Risks

- The request hot path combines DMA mapping, descriptor lifetime, queue state, and MMIO ordering; missing cleanup on partial failures can leak DMA mappings or leave invalid descriptors in commands.
- Queue teardown races are guarded with `shutdown_lock`, queue flags, barriers, and blk-mq quiesce/cancel calls. Reordering these paths risks use-after-free, missed completions, or deadlocks during reset/remove.
- Timeout handling intentionally escalates from poll to abort to reset. Changes can affect data integrity and recovery latency, especially for admin queue requests and disconnected PCI devices.
- CMB, HMB, shadow doorbell, P2PDMA, MMIO, and SGL/PRP decisions depend on controller capabilities and quirks; incorrect capability checks can cause controller-visible memory corruption or unsupported command formats.
- Dynamic quirk parsing accepts module input and affects hardware behavior globally; bad parsing or conflicts with static/DMI/ACPI quirks can make devices unreliable.
- Suspend/resume paths rely on controller power-state features, ASPM status, HMB disable/restore, and platform firmware behavior. Small changes can regress low-power states or resume reliability.

## Test/Build Signals

- Compile coverage should include `drivers/nvme/host/pci.o` with PCI, blk-mq, DMA, and optional PM enabled; `BUILD_BUG_ON()` checks enforce expected admin command sizes and IRQ affinity set support at module init.
- Runtime smoke signals include successful PCI probe, controller transition to `live`, namespace scan, correct queue count logging, working admin and I/O paths, and clean module unload/remove.
- Fault tests should cover request timeouts, aborts, reset work, surprise removal/disconnected PCI device, PCI AER frozen/permanent failure paths, and probe failure unwinding.
- Feature tests should cover PRP and SGL mapping, integrity metadata, P2PDMA/MMIO mappings, shadow doorbell buffers, CMB SQE allocation fallback, HMB enable/disable through sysfs, write/read/poll queue maps, threaded and non-threaded interrupts, and suspend/resume.
