# Research: sources/linux/drivers/scsi/qla2xxx/qla_os.c

## Purpose

`qla_os.c` is the Linux-facing orchestration layer for the QLogic/Broadcom `qla2xxx` Fibre Channel HBA driver. It binds the hardware-specific firmware and register operations to the kernel PCI, SCSI, FC transport, timer, workqueue, firmware-loader, error-recovery, and module-init interfaces. The file owns module parameters, adapter discovery, host creation, request/response queue allocation, SCSI command submission, SCSI error handling, asynchronous event dispatch, periodic watchdog behavior, PCI error recovery, firmware blob selection, and driver teardown.

It is not the low-level mailbox, IOCB builder, target-mode, discovery, or interrupt implementation itself. Instead it wires those operations together through `struct isp_operations`, `struct scsi_host_template`, `struct pci_driver`, queue structures, work events, DPC flags, and adapter/virtual-host state.

## Important APIs and Data Structures

- Module state and tunables:
  - `qla2x00_version_str`, `srb_cachep`, `ctx_cachep`, `qla_trc_array`, and `apidev_major` are global resources initialized at module load.
  - Many `ql2x*` module parameters control security, logging, queue depth, DIF/DIX, NVMe enablement, multi-queue support, firmware loading policy, reset behavior, exchange offload sizes, MSI-X, SmartSAN, RDP, and PCI error handling delay.
- Timer helpers:
  - `qla2x00_start_timer()`, `qla2x00_restart_timer()`, `qla2x00_stop_timer()`, and `qla2x00_timer()` manage the per-`scsi_qla_host_t` watchdog timer.
- Queue and command structures:
  - `struct qla_hw_data` carries adapter-wide PCI, register, firmware, DMA pool, queue, DPC, and capability state.
  - `scsi_qla_host_t` / `struct scsi_qla_host` represents a physical or virtual FC host and owns FC port lists, work lists, flags, and SCSI host linkage.
  - `struct req_que`, `struct rsp_que`, and `struct qla_qpair` are request/response queue plumbing. `qla_init_base_qpair()` binds the base qpair to the base request/response queues and adapter locks.
  - `srb_t` is the per-command private SCSI request block stored via `scsi_cmd_priv()`.
- SCSI entry points:
  - `qla2xxx_queuecommand()` is the `queuecommand` implementation for normal submission and dispatches to `qla2xxx_mqueuecommand()` when blk-mq maps a command to an online qpair.
  - `qla2x00_sp_free_dma()`, `qla2x00_sp_compl()`, `qla2xxx_qpair_sp_free_dma()`, and `qla2xxx_qpair_sp_compl()` release DMA mappings and complete SCSI commands.
  - Error handlers include `qla2xxx_eh_abort()`, `qla2xxx_eh_device_reset()`, `qla2xxx_eh_target_reset()`, `qla2xxx_eh_bus_reset()`, and `qla2xxx_eh_host_reset()`.
- Hardware operation table:
  - Multiple `static struct isp_operations` instances select PCI config, reset, firmware, NVRAM, interrupt, fabric login/logout, SCSI start, and abort routines for ISP2100/2200/23xx/24xx/25xx/81xx/82xx/8044/83xx/FX00/27xx families.
  - `qla2x00_probe_one()` chooses the correct table after `qla2x00_set_isp_flags()` classifies the PCI device.
- Linux registration structures:
  - `qla2xxx_driver_template` registers SCSI callbacks, queue mapping, scan callbacks, and host attributes.
  - `qla2xxx_err_handler` registers PCI AER/EEH callbacks.
  - `qla2xxx_pci_tbl` enumerates supported QLogic PCI device IDs.
  - `qla2xxx_pci_driver` wires probe/remove/shutdown/error handling into the PCI core.
  - `module_init(qla2x00_module_init)` and `module_exit(qla2x00_module_exit)` own global driver lifetime.

## Control Flow

- Module load:
  - `qla2x00_module_init()` verifies many firmware, IOCB, register, NVRAM, dump, and descriptor structure sizes with `BUILD_BUG_ON`.
  - It initializes trace support, creates the SRB slab cache, initializes target-mode resources with `qlt_init()`, derives `qla2x00_version_str`, attaches FC transport templates, optionally registers the char device, and registers the PCI driver.
- Probe path:
  - `qla2x00_probe_one()` selects PCI BARs, enables the device, handles kdump reductions, allocates `struct qla_hw_data`, initializes locks/lists, builds EDIF SADB free pool, classifies the ISP type, assigns reset requirements, and chooses the relevant `isp_operations`.
  - It maps I/O space through `ha->isp_ops->iospace_config()`, configures DMA addressing, allocates adapter memory via `qla2x00_mem_alloc()`, creates a SCSI host with `qla2x00_create_host()`, requests IRQs, allocates qpair maps, initializes target stage 1, configures queue register pointers, creates workqueues, initializes firmware/hardware, optionally creates blk-mq qpairs, starts the DPC thread, initializes timer and DIF/DIX protection, enables interrupts, calls `scsi_add_host()`, scans in initiator/dual mode, creates sysfs/debugfs attributes, logs adapter identity, and registers target mode.
- SCSI I/O path:
  - `qla2xxx_queuecommand()` rejects commands during unload, PCI recovery, invalid FC rport state, unsupported DIF/DIX, missing/deleted ports, offline ports, or retry-delay windows.
  - If multi-queue is active, it derives a hardware queue from `blk_mq_unique_tag()` and calls `qla2xxx_mqueuecommand()` for an online qpair.
  - Otherwise it initializes an SRB on the base qpair, assigns SCSI command type and completion callbacks, and calls `ha->isp_ops->start_scsi(sp)`.
  - The multi-queue path mirrors the base path but uses the selected qpair and `ha->isp_ops->start_scsi_mq(sp)`.
- Completion and cleanup:
  - Completion callbacks drop SRB references, set `cmd->result`, call `scsi_done()`, and signal any waiter completion.
  - DMA cleanup covers SCSI data mappings, protection SG mappings, CRC contexts, CT6/FCP command DMA pools, DIF bundling buffers, DSD lists, and per-qpair buffer descriptors.
- SCSI error handling:
  - Abort and reset handlers first detect PCI/register disconnects and coordinate with FC transport blocking.
  - Device/target resets call the selected ISP `lun_reset` or `target_reset` routine, then wait for matching outstanding commands to drain with `qla2x00_eh_wait_for_pending_commands()`.
  - Bus reset issues loop reset and waits for host-wide outstanding command drain.
  - Host reset handles virtual-port aborts, P3P FCoE context resets, workqueue flush, ISP abort, and fallback DPC scheduling.
- Deferred work:
  - `qla2x00_alloc_work()` creates `struct qla_work_evt` only if the VHA can be marked busy and is not unloading.
  - `qla2x00_post_work()` appends events to `vha->work_list` and queues `iocb_work` once.
  - `qla2x00_do_work()` dispatches AEN posting, IDC ACK, async login/logout/ADISC/PRLO, uevents, FX00 AENs, SP unmap/retry, relogin, new-session handling, GPDB/PRLI/GPSC/GNL, NACK, scan work, IIDMA, ELS PLOGI, and security association replacement.
- DPC and timer path:
  - `qla2x00_timer()` runs once per watch interval. It detects PCI errors, advances link-down counters, handles loop-down timeout policy, schedules beacon blink, EDIF timers, queued IOCB work, NVMe/ZIO threshold changes, buffer adjustment, DPC wakeups, heartbeat work, and timer restart.
  - `qla2x00_do_dpc()` is the adapter kernel thread. It sleeps until woken, then processes flags for EEH recovery, ISP unrecoverable state, FCoE context reset, FX00 reset/scan/host-info work, ISP abort, purex IOCBs, quiesce, reset markers, relogin, loop resync, NPIV config, interrupt re-enable, beacon blink, qpair online checks, ZIO threshold programming, virtual-port DPC work, and N2N link reset.
- Remove/shutdown/error paths:
  - `qla2x00_shutdown()` marks removal, cancels board-disable work, shuts down firmware/tracing, stops timer, disables interrupts, frees IRQs and firmware dumps, and disables PCI.
  - `qla2x00_remove_one()` handles normal removal, including session deletion, NVMe delete, vport termination, debugfs/sysfs removal, target removal, FC/SCSI host removal, queue and memory free, MMIO unmap, region release, and PCI disable.
  - `qla2x00_disable_board_on_pci_error()` performs a similar teardown when PCI error handling disables the board before normal remove.
- Firmware and PCI recovery:
  - `qla2x00_request_firmware()` selects one `qla_fw_blobs[]` entry by adapter family and uses `request_firmware()` under `qla_fw_lock`.
  - PCI error callbacks mark EEH busy, freeze qpairs, abort commands, dump firmware when RISC is paused, re-enable/configure hardware after slot reset, abort ISP to recover, and resume I/O after online wait.

## Dependencies

- Linux kernel subsystems:
  - PCI core and PCI error recovery (`pci_driver`, `pci_dev`, BAR selection, `pci_enable_device*`, `pci_error_handlers`).
  - SCSI midlayer (`Scsi_Host`, `scsi_cmnd`, `scsi_host_template`, `scsi_add_host`, `scsi_scan_host`, queue depth, DIF/DIX protection).
  - FC transport (`scsi_transport_fc`, `fc_remote_port_chkready`, rports, vports, FC host events).
  - DMA APIs, DMA pools, mempools, slab caches, vmalloc, workqueues, kernel threads, timers, completions, spinlocks, mutexes, atomics, firmware loader, trace arrays, IRQ affinity flags, and kobjects.
- Driver-local dependencies named by this file:
  - `qla_def.h` supplies central types, flags, macros, register layouts, and declarations.
  - `qla_target.h` supplies target-mode hooks and target command handling.
  - Hardware family routines referenced through `isp_operations` include `qla2x00_*`, `qla24xx_*`, `qla25xx_*`, `qla81xx_*`, `qla82xx_*`, `qla8044_*`, `qla83xx_*`, `qlafx00_*`, `qla27xx_*`, and `qla28xx_*` functions.
  - Discovery, FC port, NVMe, EDIF/security, debugfs/sysfs, mailbox, firmware dump, and target-mode helpers are called extensively but implemented outside this file.

## Integration Points

- PCI device binding starts at `qla2xxx_pci_driver` and `qla2xxx_pci_tbl`; probe/remove/shutdown are central integration points with the kernel device model.
- SCSI midlayer integration is through `qla2xxx_driver_template`; command submission, SCSI EH, device init/configure/destroy, scan hooks, and blk-mq queue mapping all enter through this table.
- FC transport integration occurs through `fc_attach_transport()`, `fc_host_post_event()`, rport state checks/deletes, and vport termination.
- Hardware-specific integration is through `struct isp_operations`; `qla_os.c` selects the table and then treats reset, interrupt, firmware, NVRAM, fabric, and SCSI start behavior polymorphically.
- Work and DPC flags form the file's internal event bus. Interrupt handlers, timer code, mailbox/discovery paths, and external helpers set bits or enqueue `qla_work_evt` entries; `qla2x00_do_dpc()` and `qla2x00_do_work()` consume them.
- Firmware integration is through named firmware files such as `ql2400_fw.bin`, `ql2500_fw.bin`, `ql2700_fw.bin`, and `ql2800_fw.bin`, plus `MODULE_FIRMWARE()` declarations for the older listed blobs.
- Target-mode integration appears via `qlt_init()`, `qlt_probe_one_stage1()`, `qlt_add_target()`, `qlt_remove_target()`, target memory allocation/free, and target command abort handling inside `__qla2x00_abort_all_cmds()`.

## Risks

- Probe and teardown are long, multi-stage flows with many partial-allocation labels. A missed pointer reset or mismatch between `qla2x00_mem_alloc()`, `qla2x00_mem_free()`, queue free helpers, and probe failure cleanup can cause leaks, double frees, or DMA lifetime bugs.
- The DPC/timer/interrupt/workqueue model relies on many shared bit flags and state fields. Races around `UNLOADING`, `ABORT_ISP_ACTIVE`, `IOCB_WORK_ACTIVE`, qpair online state, FC port deletion, and PCI EEH state are high-risk.
- Command abort paths temporarily release queue locks while waiting for firmware completions; correctness depends on SRB refcounting, `sp->comp`, outstanding command table ownership, and completion callbacks.
- Multi-queue routing depends on blk-mq tags matching populated `ha->queue_pair_map[]` entries and the qpair online state being updated during resets and PCI recovery.
- Module parameters can radically change behavior. Examples include disabling resets, changing queue depth, enabling DIF/DIX/NVMe/MQ, exchange offload sizing, and logging. Invalid or extreme values can stress old hardware paths.
- PCI error handling has several modes: normal/frozen/permanent failure, system-driven FLR, and timer-driven best-effort wind-down when the platform is not handling PCIe errors. These paths must avoid touching dead MMIO while still completing commands.
- `qla2x00_release_firmware()` releases cached firmware pointers but the table entries are not explicitly nulled in this file, so repeated module lifetime assumptions depend on normal module unload semantics.
- Some paths are family-specific but share generic state. Incorrect ISP classification or `isp_operations` assignment would route register access, queue layout, reset, or firmware behavior to incompatible code.

## Test and Build Signals

- Compile-time structure layout checks in `qla2x00_module_init()` are the strongest build signal. Any ABI/layout change in IOCBs, register structs, firmware dumps, NVRAM, FC descriptors, or target structures can fail a `BUILD_BUG_ON`.
- Kernel build coverage should include the `qla2xxx` driver with relevant config combinations for target mode, NVMe FC, DIF/DIX, EDIF/security, PCI error recovery, and tracing.
- Module load should create the SRB cache, initialize target resources, attach FC transport templates, register the optional char device, and register the PCI driver without warnings.
- Probe test signals include successful PCI enablement, I/O space mapping, DMA mask selection, memory allocation, IRQ request, queue map allocation, adapter initialization, DPC thread creation, timer start, `scsi_add_host()`, and expected adapter identity logs.
- Runtime I/O signals include successful `queuecommand` submission, FC rport readiness handling, target-busy returns during port retry delay/offline states, and correct command completion through `scsi_done()`.
- Error-path tests should exercise SCSI abort/device reset/target reset/bus reset/host reset, loop-down timer transitions, ISP abort retry behavior, qpair online/offline toggles, and command drain waits.
- Removal and PCI recovery tests should confirm that timers, workqueues, DPC thread, IRQs, FC ports, target resources, DMA pools, firmware dumps, queues, MMIO mappings, and PCI regions are released exactly once.
