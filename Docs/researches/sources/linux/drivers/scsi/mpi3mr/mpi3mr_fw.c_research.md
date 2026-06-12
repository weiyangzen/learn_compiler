# Research: sources/linux/drivers/scsi/mpi3mr/mpi3mr_fw.c

## Purpose

`mpi3mr_fw.c` is the firmware-facing core of the Broadcom MPI3 SCSI storage controller driver. It owns controller bring-up, reset/recovery, PCI/MSI-X resource setup, admin and operational queue creation, request posting, reply completion, firmware event registration, persistent event log polling, IOC facts/config page access, DMA buffer provisioning, and teardown.

The file sits below OS/SCSI-facing code and above the MPI3 controller register/message interface. Most public functions accept `struct mpi3mr_ioc *mrioc`, the adapter anchor containing PCI state, memory-mapped system interface registers, queue metadata, firmware facts, internal command trackers, diagnostic buffers, and SCSI host integration state.

## Important APIs and Data Structures

- Module parameters:
  - `poll_queues`: requested number of io_uring poll-mode queues.
  - `threaded_isr_poll`: enables a threaded IRQ polling path on non-RT kernels.
- Queue and buffer helpers:
  - `mpi3mr_admin_request_post()` posts MPI requests to the admin request queue.
  - `mpi3mr_op_request_post()` posts SCSI/operational MPI requests to an operational request queue.
  - `mpi3mr_process_admin_reply_q()` and `mpi3mr_process_op_reply_q()` drain reply descriptors.
  - `mpi3mr_add_sg_single()`, `mpi3mr_build_zero_len_sge()`, `mpi3mr_get_reply_virt_addr()`, `mpi3mr_get_sensebuf_virt_addr()`, and `mpi3mr_repost_sense_buf()` manage SGE/reply/sense-buffer plumbing.
- Controller lifecycle:
  - `mpi3mr_setup_resources()` and `mpi3mr_cleanup_resources()` manage PCI enablement, BAR mapping, MSI-X capability discovery, DMA mask setup, and interrupt cleanup.
  - `mpi3mr_init_ioc()` performs first initialization.
  - `mpi3mr_reinit_ioc()` rebuilds the controller after reset/resume.
  - `mpi3mr_cleanup_ioc()` sends controller cleanup/reset/shutdown sequencing.
  - `mpi3mr_free_mem()` and `mpi3mr_memset_buffers()` release or reuse allocated controller memory.
- Reset and fault handling:
  - `mpi3mr_get_iocstate()` classifies controller state from IOC status/config registers plus `mrioc->unrecoverable`.
  - `mpi3mr_issue_reset()` issues host diagnostic soft reset or diag-fault reset.
  - `mpi3mr_issue_and_process_mur()` performs Message Unit Reset.
  - `mpi3mr_soft_reset_handler()` is the main blocking reset/recovery path.
  - `mpi3mr_check_rh_fault_ioc()` faults the controller and captures diagnostic context for init-time timeout/fault cases.
- Firmware config and events:
  - `mpi3mr_issue_iocfacts()` and `mpi3mr_process_factsdata()` retrieve and cache firmware capabilities.
  - `mpi3mr_issue_iocinit()` sends IOC Init with reply/sense queues and driver info.
  - `mpi3mr_issue_event_notification()` and `mpi3mr_process_event_ack()` handle firmware event subscription/acknowledgment.
  - `mpi3mr_process_cfg_req()` is the generic config-page transaction helper; exported wrappers read/write device, SAS PHY, SAS expander, enclosure, SAS IO unit, and driver pages.
- Persistent event log:
  - `mpi3mr_pel_get_seqnum_post()`, `mpi3mr_pel_get_seqnum_complete()`, `mpi3mr_pel_wait_post()`, and `mpi3mr_pel_wait_complete()` maintain asynchronous PEL wait/get-sequence flow.

Key data structures used from `mpi3mr.h` and MPI headers include `struct mpi3mr_ioc`, `struct mpi3mr_drv_cmd`, `struct op_req_qinfo`, `struct op_reply_qinfo`, `struct segments`, `struct mpi3_*_request`, `struct mpi3_default_reply_descriptor`, `struct mpi3_default_reply`, `struct mpi3_ioc_facts_data`, `struct diag_buffer_desc`, and `struct dma_memory_desc`.

## Control Flow

### Initialization

Initial probe-side setup is split between PCI resources and IOC firmware initialization:

1. `mpi3mr_setup_resources()` enables PCI memory access, requests memory BARs, maps the system interface registers, sets bus mastering, negotiates DMA mask, records MSI-X vector count, stores driver data, disables interrupts, and derives requested poll queue count.
2. `mpi3mr_init_ioc()` repeatedly attempts bring-up:
   - `mpi3mr_bring_ioc_ready()` moves the controller to reset and then ready state. It may issue MUR or soft reset depending on the observed IOC state and fault bits.
   - `mpi3mr_setup_isr(..., 1)` installs a single interrupt vector so admin commands can complete.
   - `mpi3mr_issue_iocfacts()` retrieves firmware facts; `mpi3mr_process_factsdata()` populates local limits, sizes, protocol flags, capabilities, firmware version, DMA width, throttle values, and diagnostic sizes.
   - The driver derives host I/O limits, SAS transport enablement, reply size, DMA mask, timestamp update interval, diagnostic buffers, ioctl DMA buffers, reply/sense pools, and chain buffers.
   - `mpi3mr_issue_iocinit()` posts reply-free and sense-buffer queues plus driver information to firmware.
   - `mpi3mr_print_pkg_ver()` reads firmware package manifest data.
   - `mpi3mr_setup_isr(..., 0)` re-allocates full MSI-X vectors and optional poll vectors.
   - `mpi3mr_create_op_queues()` creates operational reply/request queue pairs via admin queue commands.
   - PEL sequence memory and I/O throttle groups are allocated as needed.
   - `mpi3mr_enable_events()` unmasks driver-required events and sends event notification.
   - Trigger configuration is refreshed.

### Request Posting and Completion

Admin requests are serialized with `admin_req_lock`, checked for full queue, reset state, PCI error recovery, copied into the admin request queue, and posted by writing the producer index register.

Operational requests use per-queue spinlocks. `mpi3mr_op_request_post()` checks request queue fullness, opportunistically drains the corresponding reply queue when full, rejects submissions during reset/PCI error recovery, optionally applies reply-queue full backpressure, copies the MPI request into the proper segment, increments pending I/O count, possibly enables threaded IRQ polling, and writes the operational producer index.

Reply completion paths use phase bits and consumer indexes:

- `mpi3mr_process_admin_reply_q()` drains admin reply descriptors while no reset/unrecoverable condition is active. It updates admin request CI, dispatches each descriptor through `mpi3mr_process_admin_reply_desc()`, reposts reply buffers, periodically writes CI, and protects against concurrent processing with `admin_reply_q_in_use`.
- `mpi3mr_process_op_reply_q()` does the same for operational reply queues, updating the request queue CI from descriptors, calling the OS-visible `mpi3mr_process_op_reply_desc()`, decrementing pending I/O counters, and optionally yielding to threaded ISR polling after a high completion count.
- `mpi3mr_get_drv_cmd()` maps host tags to internal command trackers. Completion copies reply/sense data, records IOC status/loginfo, completes waiters, or invokes callbacks.
- Firmware event notifications with invalid host tag are routed to `mpi3mr_handle_events()`, which updates `change_count`, prints debug event names, and calls OS event handling.

### Interrupts and Polling

`mpi3mr_setup_isr()` allocates MSI-X vectors, with vector 0 reserved for admin and other vectors mapped to operational queues. On non-RT kernels, `mpi3mr_isr()` uses `mpi3mr_isr_primary()` as the primary path and `mpi3mr_isr_poll()` as the threaded path when queue pending count remains high. On RT kernels, only the primary handler is registered.

`mpi3mr_blk_mq_poll()` exposes block-mq polling for selected queues but returns no work during reset, prepare-for-reset, unrecoverable, or PCI error recovery states.

### Reset and Recovery

`mpi3mr_soft_reset_handler()` is the central recovery routine. It blocks concurrent resets with `reset_mutex`, blocks SCSI requests, disables BSGs, optionally releases/masks diagnostic buffers and events, waits for host I/O, disables interrupts, optionally performs a diagnostic fault reset for snapdump, then issues a soft reset. It waits for admin/op reply processors to drain, flushes delayed/internal/host commands and firmware event lists, invalidates device handles, clears bitmaps and queue memory, releases diagnostic buffers, and calls `mpi3mr_reinit_ioc()`. On success it unblocks requests, restarts PEL wait and watchdog work, and clears reset flags. On failure it marks the controller unrecoverable and flushes pending commands.

The watchdog runs periodically in `mpi3mr_watchdog_work()`. It emits fault uevents captured during init, checks PCI presence, flushes unrecoverable controllers, handles invalid I/O completions, drains missed admin ISR work, syncs firmware timestamp, handles prepare-for-reset timeout, observes reset history and fault state, populates diagnostic trigger data, waits for diag-save completion, and invokes soft reset when recoverable faults require it.

### Configuration Pages and Events

`mpi3mr_process_cfg_req()` abstracts config page header/read/write actions. It validates page attribute versus requested action, allocates coherent DMA memory, attaches an SGE to the config request, copies write data when required, posts the request through `mpi3mr_post_cfg_req()`, then copies read data back to the caller on success.

The exported config helpers follow a common pattern: read page header, verify success where appropriate, set address/action, then read or write the page. Device, SAS PHY, SAS expander, and enclosure page helpers leave final IOC status interpretation to callers, while SAS IO unit and driver page helpers treat non-success as failure.

## Dependencies

- Local header `mpi3mr.h` defines adapter structures, constants, logging/debug macros, exported prototypes, and MPI/uapi includes.
- Linux kernel facilities used include PCI core, DMA coherent allocation and DMA pools, MSI-X allocation/affinity, IRQ/threaded IRQ APIs, spinlocks, mutexes, atomics, completions, bitmaps, workqueues, SCSI host/block-mq hooks, kobject uevents, endian conversion helpers, `ioremap`, MMIO `readl/writel`, and `lo_hi_readq`.
- MPI3 protocol structures and constants are consumed heavily through included MPI headers exposed by `mpi3mr.h`.
- OS/device model hooks implemented elsewhere include `mpi3mr_os_handle_events()`, `mpi3mr_process_op_reply_desc()`, `mpi3mr_wait_for_host_io()`, `mpi3mr_flush_host_io()`, `mpi3mr_cleanup_fwevt_list()`, `mpi3mr_flush_delayed_cmd_lists()`, `mpi3mr_flush_cmds_for_unrecovered_controller()`, device/enclosure/SAS transport helpers, diagnostic-buffer helpers, and trigger helpers.

## Integration Points

- Build integration: `sources/linux/drivers/scsi/mpi3mr/Makefile` links `mpi3mr_fw.o` into `mpi3mr.o` when `CONFIG_SCSI_MPI3MR` is enabled.
- SCSI/block layer: `mpi3mr_blk_mq_poll()` integrates with blk-mq polling; reset handlers call `scsi_block_requests()` and `scsi_unblock_requests()`, and initialization sets host limits and SAS transport template fields.
- PCI subsystem: resource setup/cleanup, MSI-X allocation, IRQ vector lookup, BAR mapping, DMA mask negotiation, PCI state save, and driver data association are all in this file.
- Firmware/admin command clients: other driver components call exported queue posting, config page, event ack, PEL, reset, watchdog, memory, and lifecycle APIs.
- Diagnostics and userspace notification: fault data flows into diagnostic trigger state and `KOBJ_CHANGE` uevents with driver, IOC ID, and fault information.
- SAS transport/topology: config page helpers and event handling feed transport and OS-side discovery/removal logic implemented outside this file.

## Risks

- Queue phase/index correctness is critical. Incorrect consumer/producer index handling, pending-I/O accounting, or segmented queue addressing can lose completions or corrupt firmware queues.
- Reset concurrency is delicate. The file coordinates ISR paths, polling threads, SCSI blocking, admin/op queue in-use flags, command completions, PEL callbacks, watchdog rescheduling, and PCI error recovery. Races can produce stuck resets or commands completed twice.
- Timeout paths often fault the controller or mark it unrecoverable. Any false timeout, missed completion, or stale `MPI3MR_CMD_PENDING` state has severe availability impact.
- DMA sizing and address translation depend on IOC facts, register-derived request/reply entry sizes, and coherent allocation alignment. Firmware fact changes after reset are only partially tolerated.
- `mpi3mr_process_factsdata()` assigns `mrioc->facts.dma_mask` twice from the same flags expression; this is harmless duplication but a maintenance smell.
- `mpi3mr_print_ioc_info()` appears to test capabilities using `mrioc->facts.protocol_flags` when building the capabilities string, even though the capability table values are IOC capability bits. That may underreport capabilities in logs.
- `mpi3mr_memset_buffers()` clears command reply buffers using `sizeof(*reply_pointer)` rather than `mrioc->reply_sz`; if reply storage is larger than the pointed-to type, stale bytes may remain in reused reply buffers.
- Several allocation helpers return failure without immediately freeing partially allocated per-queue segments; callers often clean up, but error-path ownership must remain consistent.
- Poll-queue and threaded-ISR behavior changes under `CONFIG_PREEMPT_RT`, so completion latency and locking assumptions differ by kernel configuration.

## Test and Build Signals

- Compile signal: enable `CONFIG_SCSI_MPI3MR` so `mpi3mr_fw.o` is built into the `mpi3mr` driver object. A useful compile target is the kernel subtree containing `drivers/scsi/mpi3mr`.
- Static checks should focus on sparse/endian conversions, DMA address truncation, lock ordering around queue/reset paths, and unchecked allocation cleanup in queue allocation helpers.
- Runtime smoke signals:
  - Probe logs show PCI BAR mapping, MSI-X vector count, IOC ready transition, IOC facts, firmware version/package version, queue creation counts, and successful controller initialization.
  - Interrupt path drains admin and operational reply queues without `admin_pend_isr` watchdog warnings.
  - Port enable completes and topology/device events are delivered and acknowledged.
  - Reset injection or firmware reset-history events recover through `mpi3mr_soft_reset_handler()` and `mpi3mr_reinit_ioc()` without marking the controller unrecoverable.
  - PEL wait/get-sequence loops restart after reset when PEL is enabled.
  - Diagnostic buffer post/repost/release paths do not leak or leave trigger state stale.
- Failure-path tests should exercise admin command timeouts, operational queue full handling, reply-queue backpressure, PCI device-not-present checks, reset during active I/O, poll queues enabled/disabled, and recoverable versus unrecoverable fault codes.
