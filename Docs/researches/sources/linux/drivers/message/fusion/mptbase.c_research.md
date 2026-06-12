# Research: sources/linux/drivers/message/fusion/mptbase.c

## Purpose

`mptbase.c` is the shared core for the Linux Fusion MPT driver family. It owns the common PCI adapter lifecycle, IOC bring-up and recovery, interrupt reply dispatch, message-frame allocation, configuration-page access, event notification, reset coordination, firmware upload/download support, RAID metadata helpers, and optional procfs status reporting for LSI Fusion MPT SPI, FC, SAS, LAN, target, and ioctl protocol drivers.

The file deliberately exports a broad service surface. Protocol-specific modules register callbacks through this base, obtain request frames, post work to IOC FIFOs, receive replies from the common interrupt handler, subscribe to event/reset notifications, and use shared config/RAID/reset helpers.

## Important APIs And Data Structures

- Module parameters: `mpt_msi_enable_spi`, `mpt_msi_enable_fc`, `mpt_msi_enable_sas`, `mpt_channel_mapping`, `mpt_debug_level`, and exported `mpt_fwfault_debug` tune MSI use, channel mapping, runtime debug masks, and firmware fault handling.
- Global adapter registry: `LIST_HEAD(ioc_list)` tracks live `MPT_ADAPTER` instances and is exported for protocol drivers.
- Callback registries: `MptCallbacks`, `MptDriverClass`, `MptEvHandlers`, `MptResetHandlers`, `MptDeviceDriverHandlers`, and `MptCallbacksName` map callback indexes to reply handlers, driver classes, event hooks, reset hooks, PCI probe/remove hooks, and printable names.
- Registration APIs: `mpt_register`, `mpt_deregister`, `mpt_event_register`, `mpt_event_deregister`, `mpt_reset_register`, `mpt_reset_deregister`, `mpt_device_driver_register`, and `mpt_device_driver_deregister` are the base driver's extension mechanism for protocol drivers.
- Message-frame APIs: `mpt_get_msg_frame`, `mpt_put_msg_frame`, `mpt_put_msg_frame_hi_pri`, `mpt_free_msg_frame`, and `mpt_send_handshake_request` manage request-frame ownership and post frames to normal, high-priority, or doorbell-handshake paths.
- Adapter lifecycle APIs: `mpt_attach`, `mpt_detach`, optional `mpt_suspend`, optional `mpt_resume`, `mpt_verify_adapter`, `mpt_GetIocState`, `mpt_HardResetHandler`, and `mpt_Soft_Hard_ResetHandler` bind this base layer to PCI devices and recovery flows.
- Configuration and metadata APIs: `mpt_config`, `mpt_findImVolumes`, `mpt_raid_phys_disk_pg0`, `mpt_raid_phys_disk_pg1`, `mpt_raid_phys_disk_get_num_paths`, `mptbase_sas_persist_operation`, `mpt_alloc_fw_memory`, and `mpt_free_fw_memory` provide common firmware/config-page operations.
- Core per-adapter state is stored in `MPT_ADAPTER`, including PCI device, MMIO register mapping, bus type, request/reply frame pools, sense buffers, DMA mask, callback-related management commands, reset flags, firmware event queues, RAID/SPI/FC/LAN cached data, and bound-port `alt_ioc` links.
- Hardware-facing request/reply and config structures include MPI types such as `MPT_FRAME_HDR`, `IOCInit_t`, `IOCFactsReply_t`, `PortFactsReply_t`, `Config_t`, `ConfigReply_t`, `EventNotificationReply_t`, `SasIoUnitControlRequest_t`, RAID page structures, and scatter-gather element types.

## Control Flow

Module load runs `fusion_init`, prints version/copyright data, clears callback tables, registers `mptbase_reply` as the internal base callback, registers `mpt_ioc_reset` as the base reset hook, and creates procfs entries when `CONFIG_PROC_FS` is enabled. Module unload deregisters the base reset hook and removes procfs root entries.

PCI attach is driven through exported `mpt_attach`. It allocates `MPT_ADAPTER`, maps PCI memory with `mpt_mapresources`, selects 32-bit or 64-bit SGE builders, initializes locks, completions, queues, workqueues, bus type, MSI policy, and the global IOC list, detects bound sibling ports, creates firmware event workqueues, then calls `mpt_do_ioc_recovery` with `MPT_HOSTEVENT_IOC_BRINGUP`. On success it calls registered per-protocol PCI probe hooks, creates per-IOC procfs entries, and starts delayed fault polling.

IOC bring-up/recovery is centralized in `mpt_do_ioc_recovery`. It disables interrupts and activity, coordinates any `alt_ioc`, makes firmware READY through `MakeIocReady`, fetches IOC and port facts, optionally enables additional PCI regions for download-boot firmware, requests IRQ/MSI during bring-up, allocates/primes request/reply/sense/chain buffers through `PrimeIocFifos`, sends `IOCInit` and `PortEnable`, optionally uploads firmware, enables event notifications, reenables interrupts, and then performs bus-specific discovery/config reads for SAS, FC, or SPI.

Interrupt handling starts in `mpt_interrupt`, which drains the IOC Reply FIFO. Context replies go to `mpt_turbo_reply`; address replies go to `mpt_reply`. Both resolve the callback index, map request/reply frames, log IOC status or bus-specific log info, call the registered protocol callback, and free the original message frame when requested.

Internal base replies use `mptbase_reply`. Event notifications are routed through `ProcessEventNotification`; config and SAS IO unit control replies complete `ioc->mptbase_cmds`; event acknowledgments are just logged. Event notification processing optionally logs event text, updates RAID/discovery state, invokes registered event handlers, and sends `EventAck` when needed.

Reset flow has soft and hard paths. `mpt_SoftResetHandler` attempts a message-unit reset for non-FC adapters, notifies reset handlers at setup/pre/post phases, re-fetches facts, reprimes FIFOs, reinitializes the IOC, and reenables interrupts. `mpt_HardResetHandler` serializes reset ownership, notifies registered reset handlers for this IOC and bound peer, and delegates full recovery to `mpt_do_ioc_recovery`. `mpt_Soft_Hard_ResetHandler` tries soft reset first and falls back to hard reset.

Detach through `mpt_detach` stops polling and firmware event workqueues, removes procfs entries, calls registered protocol remove hooks, masks interrupts, synchronizes IRQ handling, clears interrupt status, and calls `mpt_adapter_dispose`. Disposal disables the adapter, frees DMA pools and cached metadata, unregisters IRQ/MSI, unmaps MMIO, releases PCI regions, unlinks from `ioc_list`, clears bound-port links, and frees `MPT_ADAPTER`.

## Dependencies

- Linux kernel subsystems: module parameters, PCI, DMA coherent memory, IRQs, workqueues/kthreads, spinlocks, mutexes, completions, linked lists, procfs/seq_file, delays, and optional power management.
- SCSI layer: includes `<scsi/scsi_host.h>` and uses `shost_priv` for dead IOC command flushing via the SCSI host private data path.
- Fusion MPT local definitions: `mptbase.h` supplies the adapter, callback, MPI, config, RAID, logging, and helper macro contracts used throughout this file.
- MPI protocol headers: the file relies heavily on MPI constants, request/reply layouts, page types, IOC status values, event IDs, and diagnostic register definitions; it additionally includes `lsi/mpi_log_fc.h`.
- Protocol drivers: the exported callback and device-driver registration tables are intended for modules such as SPI, FC, SAS, LAN, target, and ioctl drivers. The base does not implement those protocols directly, but dispatches replies, events, and reset phases to them.
- Hardware registers: `SYSIF_REGS` fields such as `ReplyFifo`, `RequestFifo`, `RequestHiPriFifo`, `Doorbell`, `IntStatus`, `IntMask`, `Diagnostic`, `WriteSequence`, and PIO diagnostic registers are accessed through `readl`, `writel`, `inl`, and `outl` wrappers.

## Integration Points

- PCI bus drivers call `mpt_attach` and `mpt_detach`, and power-management-enabled builds can use `mpt_suspend` and `mpt_resume`.
- Protocol drivers must register reply callbacks before using IOC resources. Reply dispatch depends on the `cb_idx` encoded into request message context fields by `mpt_get_msg_frame`, `mpt_put_msg_frame`, or `mpt_send_handshake_request`.
- Protocol drivers can register event and reset handlers; the base filters reset callbacks by registered driver class and IOC bus type through `mpt_signal_reset`.
- Management commands use `ioc->mptbase_cmds` completion state, protected by `mptbase_cmds.mutex`, and share the base callback path.
- `mpt_config` is the central integration point for config-page readers/writers across the driver family. It depends on an operational IOC and retries once after timeout-triggered reset.
- Procfs, when compiled in, exposes `/proc/mpt/summary`, `/proc/mpt/version`, and per-IOC `info`/`summary` entries backed by the live `ioc_list`.
- Firmware fault polling uses `mpt_fault_reset_work`, delayed workqueues, and optionally a dead-IOC removal kthread that calls `pci_stop_and_remove_bus_device_locked`.

## Risks

- Hardware-state sequencing is fragile: doorbell handshakes, diagnostic reset magic sequences, interrupt masking, and FIFO priming must happen in exact order or recovery can hang or leave the IOC unusable.
- Reset serialization is complex. `ioc_reset_in_progress`, `taskmgmt_in_progress`, `taskmgmt_quiesce_io`, bound `alt_ioc` state, and callback notifications must stay consistent across soft reset, hard reset, timer work, command timeout, and detach.
- Message-frame ownership is easy to corrupt. Frames are recycled through `FreeQ`, reply callbacks decide whether to free requests, and timeout/reset paths sometimes free frames after failed management commands.
- DMA and address-width handling has device-specific behavior, including 64-bit SGE builders, 1078 addressing errata, 35/36-bit fallback logic, host page buffers, and cached firmware images shared with bound IOCs.
- Detach and fault work interact with asynchronous workqueues, IRQs, procfs removal, protocol remove hooks, and dead-device PCI removal; races could create use-after-free or missed cleanup if ordering changes.
- Endianness handling is manual and uneven. Many MPI replies are explicitly converted, but comments in LAN config reads note missing normalization for multi-byte fields.
- Error codes are historical and inconsistent, mixing kernel errors with ad hoc negative values such as `-99`, `-999`, and context-specific return meanings.
- `mpt_device_driver_deregister` assumes a non-NULL registered handler before dereferencing `dd_cbfunc->remove`; invalid deregistration order could crash.
- Several paths depend on firmware behavior and long waits, including 60-second operational waits, 300-second SAS/IR port enable, firmware upload/download, and discovery quiesce polling.

## Test And Build Signals

- Build configuration signals are embedded in conditional code: `CONFIG_PROC_FS` controls procfs creation/readers, `CONFIG_PM` controls suspend/resume exports, `CONFIG_FUSION_LOGGING` controls detailed event logging, and `MFCNT` enables message-frame count diagnostics.
- Compile coverage should include the exported symbol set at the end of the file and the module entry points `module_init(fusion_init)` and `module_exit(fusion_exit)`.
- Kernel build validation should target the Fusion MPT driver objects that include this base file and confirm the local MPI/header contracts from `mptbase.h` still match all function signatures and structure fields used here.
- Runtime bring-up signals are kernel logs from `show_mptmod_ver`, IOC capability printing, PCI/MSI allocation, IOC facts/port facts, FIFO priming, `IOCInit`, `PortEnable`, event notification enablement, and per-bus config reads.
- Runtime failure signals include `Doorbell ACK timeout`, `Doorbell INT timeout`, `Handshake reply failure`, `Wait IOC_READY state timeout`, `Wait IOC_OP state timeout`, `Unable to allocate interrupt`, `firmware upload failure`, `Diagnostic reset FAILED`, and config timeout messages that trigger reset and retry.
- Functional smoke signals are successful protocol callback registration, non-empty request frames from `mpt_get_msg_frame`, replies drained by `mpt_interrupt`, successful `mpt_config` page-header/page-read operations, visible procfs summaries when enabled, and successful reset-handler pre/post notifications during injected reset or timeout scenarios.
