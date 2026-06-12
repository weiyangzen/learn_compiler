# Research: sources/linux/drivers/scsi/ips.c

## Purpose

`ips.c` is the Linux SCSI low-level driver for IBM/Adaptec ServeRAID PCI controllers. It binds PCI devices with IBM and Adaptec IDs, initializes ServeRAID adapters, registers them as SCSI hosts, translates logical-drive and physical-device SCSI commands into controller command blocks, handles interrupts and error recovery, and supports management pass-through commands used by ServeRAID utilities.

The driver supports multiple controller families through runtime-selected function pointers: older Copperhead controllers using programmed I/O, Copperhead controllers using memory-mapped I/O, and Morpheus/Marco-style controllers using I2O-style queues. It also contains firmware/BIOS flash support, first-failure data capture timestamp/reset reporting, reboot-time cache flushing, and hotplug remove handling.

## Important APIs and Data Structures

The primary kernel-facing API is `ips_driver_template`, a `struct scsi_host_template` that supplies `ips_info`, `ips_queue`, `ips_eh_abort`, `ips_eh_reset`, proc-style host info callbacks, `ips_sdev_configure`, and `ips_biosparam`. PCI integration is through `ips_pci_driver`, `ips_pci_table`, `ips_insert_device`, and `ips_remove_device`. Module integration uses `module_init(ips_module_init)`, `module_exit(ips_module_exit)`, `MODULE_DEVICE_TABLE`, and a boot/module option parser for the `ips=` option.

The central runtime object is `ips_ha_t`, used as host-adapter state. From this file's usage it contains PCI device state, I/O and MMIO resource addresses, DMA-coherent inquiry/config/status/command buffers, active/free/wait queues, controller limits, adapter identity, NVRAM/config/subsystem data, logical-drive information, pass-through buffers, flash buffers, reset and FFDC state, and a `func` table for adapter-family operations.

Commands are represented by `ips_scb_t` command blocks. Each SCB carries the original `struct scsi_cmnd`, command wire image, DCDB table for physical devices, scatter-gather list, DMA bus addresses, callback, timeout, status bytes, target/channel/LUN, data length, breakup state for oversized transfers, and queue linkage. The last SCB slot is reserved for internal synchronous commands such as flush, inquiry, NVRAM page access, config reads, and FFDC.

The driver manages three local queues: an SCB active/free queue using `ips_scb_queue_t`, a normal SCSI wait queue using `struct scsi_cmnd::host_scribble`, and a controller-operation pass-through queue using `ips_copp_queue_t` plus `ips_copp_wait_item_t`. Important helpers include `ips_getscb`, `ips_freescb`, `ips_putq_scb_head`, `ips_removeq_scb_head`, `ips_removeq_scb`, `ips_putq_wait_tail`, `ips_removeq_wait_head`, `ips_removeq_wait`, `ips_putq_copp_tail`, `ips_removeq_copp_head`, and `ips_removeq_copp`.

Important internal APIs include `ips_setup_funclist`, `ips_hainit`, `ips_next`, `ips_send_cmd`, `ips_send_wait`, `ips_wait`, `ips_chkstatus`, `ips_map_status`, `ips_intr_copperhead`, `ips_intr_morpheus`, `ips_done`, `ips_make_passthru`, `ips_usrcmd`, `ips_cleanup_passthru`, `ips_allocatescbs`, `ips_deallocatescbs`, `ips_init_phase1`, `ips_init_phase2`, `ips_register_scsi`, and the adapter-specific issue/init/reset/status functions.

## Control Flow

Module load registers the PCI driver, orders discovered controllers, registers each initialized controller with the SCSI layer, and installs a reboot notifier. PCI probe enables the device, claims regions, runs `ips_init_phase1`, then `ips_init_phase2`. Phase 1 finds an adapter slot, records PCI BARs, maps MMIO if present, allocates host-adapter state and DMA/coherent work buffers, sets a 64-bit or 32-bit DMA mask, selects adapter-family function pointers, resets or initializes the adapter if needed, and stores the adapter in global arrays. Phase 2 requests the IRQ, allocates a temporary SCB, performs higher-level adapter initialization through `ips_hainit`, frees the temporary SCB, and allocates the final command-block pool.

`ips_hainit` initializes status queues and interrupts, emits FFDC reset data, reads controller configuration and status, identifies the controller type, reads subsystem parameters, writes driver/NVRAM status, clears stripe locks when required, derives SCSI target/channel limits, computes max transfer size and max concurrent commands, applies Lite-adapter command limits, and records initiator IDs for physical channels.

Normal SCSI I/O enters through `ips_queue_lck`. The queue path rejects inactive adapters, queue overflow, and commands addressed to initiator IDs. Pass-through commands are detected by an `IPS_IOCTL_COMMAND` CDB addressed to channel 0, adapter ID, LUN 0, with an SG buffer beginning with `COPP`; those commands enter the COPP queue. Other commands enter the normal wait queue. Both paths call `ips_next` to dispatch work.

`ips_next` gives pass-through commands priority while limiting active ioctl count. It allocates an SCB, linearizes and validates the pass-through buffer, handles immediate management commands such as controller count, builds user commands or flash commands, then issues them through `ips_send_cmd`. Normal SCSI commands are removed from the wait queue when an SCB is available, mapped with `scsi_dma_map`, converted into controller S/G entries, annotated with command direction and transfer length, and passed to `ips_send_cmd`.

`ips_send_cmd` translates logical bus 0 commands into ServeRAID logical-drive operations or synthetic SCSI responses. It handles inquiry, test-unit-ready, request-sense, mode-sense, read-capacity, READ/WRITE 6 and 10, reserve/release, and several no-op success commands. Unsupported logical-drive commands get check-condition sense for invalid opcode. Commands to physical buses are wrapped as DCDB or extended DCDB commands, with per-target serialization through `dcdb_active`. The final hardware submission is delegated to the selected `ha->func.issue` implementation.

Interrupts enter through `do_ipsintr`, which locks the SCSI host, calls the selected family interrupt handler, unlocks, then calls `ips_next` to drain more queued work. Copperhead interrupt handling consumes status queue entries; Morpheus consumes I2O outbound message entries. Both validate command IDs, call `ips_chkstatus`, recover the SCB from the status record, and invoke the SCB callback. Internal synchronous commands use `ipsintr_blocking`; normal and pass-through commands use `ipsintr_done` and then `ips_done`.

Completion removes commands from active queues, maps controller status to SCSI results, handles logical-drive synthetic data generation after successful inquiry/mode-sense/read-capacity operations, copies pass-through status and payloads back to the SCSI SG buffer, clears physical-device active bits, unmaps DMA, returns SCBs to the free list, and calls `scsi_done`. Oversized or broken-up SG transfers are reissued in chunks until all segments complete.

Error handling includes `ips_eh_abort`, which removes a command from COPP or normal wait queues if it has not been issued, and `ips_eh_reset`, which first attempts a cache flush and only performs physical reset if communication fails or an ioctl explicitly requested reset. Failed resets mark the adapter inactive and complete active/pending commands with error. Successful resets clear adapter state, emit FFDC reset data when supported, fail active commands with `DID_RESET`, clear DCDB and ioctl counters, and restart queue dispatch.

Remove and shutdown paths flush controller cache before freeing resources. `ips_release` removes the SCSI host, sends a flush command, clears global pointers, frees adapter memory, frees the IRQ, and drops the SCSI host reference. The reboot notifier also sends flush commands on restart, halt, or poweroff.

## Dependencies

The file depends on Linux PCI, SCSI, DMA mapping, interrupt, proc/seq-file, reboot notifier, time, delay, MMIO, and module APIs. Important external calls include `pci_register_driver`, `pci_enable_device`, `pci_request_regions`, `pci_resource_start`, `ioremap`, `request_irq`, `free_irq`, `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, `scsi_remove_host`, `scsi_done`, `scsi_change_queue_depth`, `scsi_dma_map`, `scsi_dma_unmap`, `dma_alloc_coherent`, `dma_free_coherent`, `dma_map_single`, `dma_unmap_single`, `scsi_sg_copy_to_buffer`, and `scsi_sg_copy_from_buffer`.

The direct local header dependency is `ips.h`, which provides the adapter data types, command layouts, status bit layouts, constants, register offsets, opcodes, adapter IDs, and helper macros referenced throughout this file. This report does not rely on that header's contents beyond the symbol names and structure fields used in `ips.c`.

Hardware dependencies are the ServeRAID register protocols. Copperhead paths use I/O port or MMIO registers such as host interrupt/status, command address, command control, status queue pointers, and flash access ports. Morpheus/Marco paths use memory-mapped I2O inbound/outbound queues, I960 message and interrupt registers, and controller reset doorbells. The command protocol depends on ServeRAID logical I/O, DCDB, extended DCDB, NVRAM page, config, flash, and FFDC command formats.

## Integration Points

SCSI integration is through the host template and host-private adapter state. The driver exposes logical drives on channel 0 as DASD-like devices and exposes physical buses on higher channels through DCDB commands while restricting direct access to physical disks in some inquiry/error paths. Device configuration adjusts queue depth for tagged disk devices and suppresses mode sense pages 8 and 3f.

PCI integration discovers three PCI ID patterns, uses shared IRQs, records the `Scsi_Host` with `pci_set_drvdata`, and releases regions and disables the device on remove. Controller ordering is adjusted before SCSI registration using NVRAM adapter-order data or legacy ordering rules that prioritize certain ServeRAID families.

Management integration is through SCSI pass-through commands addressed to the controller pseudo-device. The pass-through path supports querying controller count, user/controller commands, adapter reset requests, firmware download, BIOS erase/write/verify, and copying command status back into the supplied SG buffer.

Firmware and NVRAM integration includes reading adapter status, reading configuration, reading subsystem parameters, writing driver and BIOS version into NVRAM page 5, reading BIOS version either from flash registers or via controller command, and emitting FFDC reset/time records.

Reboot integration uses a notifier to flush each active controller cache before restart, halt, or poweroff. Proc/seq-file integration exposes general host/controller information through `ips_show_info` and `ips_host_info`.

## Risks

The driver is highly stateful and relies on host locks around queue manipulation, but some paths deliberately unlock while building commands or copying pass-through data. Races around command timeout, interrupt completion, abort/reset, and queue removal are sensitive because SCBs, `host_scribble`, and COPP items carry ownership state.

The pass-through interface accepts management command packets from SCSI SG buffers and can trigger controller reset, firmware download, BIOS flashing, and DMA to an ioctl buffer. Length validation exists, but any mistake in buffer sizing, command filtering, timeout handling, or flash-buffer ownership can affect controller firmware or kernel memory.

DMA lifetime is complex. Normal commands use `scsi_dma_map`, firmware download can use `dma_map_single`, internal structures use coherent DMA, and pass-through commands point into a coherent ioctl buffer. The free path must match `IPS_SCB_MAP_SG` and `IPS_SCB_MAP_SINGLE` flags exactly to avoid leaks or invalid unmaps.

The code reserves the last SCB for internal commands and excludes it from the free list. Callers that use `ha->scbs[ha->max_cmds - 1]` depend on `max_cmds` being initialized and SCBs being allocated in the expected phase. Reset, release, flush, and init paths all use this convention.

Hardware waits are long and sometimes busy-loop with `MDELAY` or `udelay`, especially adapter initialization, reset, flush polling, and BIOS flash operations. These paths can delay boot, module load, reset recovery, or management operations for tens or hundreds of seconds.

Status handling must correctly distinguish logical-drive status, physical-device DCDB status, recovered errors, underruns, check conditions, and reset/timeout cases. The code intentionally hides direct physical disk access in some cases and fabricates SCSI inquiry/capacity/mode data for logical drives, so regressions can change device discovery behavior.

Resource cleanup has several staged lifetimes: temporary HA allocation before SCSI host registration, copying HA state into SCSI host private data, replacing IRQ dev_id during registration, coherent allocations, MMIO mapping, global arrays, and PCI driver data. Error paths must preserve that ordering to avoid stale IRQ handlers, leaked DMA buffers, or use-after-free.

## Test and Build Signals

Build signals include successful compilation with current PCI/SCSI/DMA APIs, no missing host-template fields, no type errors around `enum scsi_qc_status`, `struct queue_limits`, `sector_t`, DMA addresses, `time64_t`, and SCSI SG helpers, and successful resolution of the many `IPS_*` command, register, and structure symbols.

Probe-time smoke signals are successful PCI enable and region claim, MMIO mapping when present, DMA mask setup, coherent allocation of inquiry/status/config/logical-drive/ioctl buffers, adapter-family function selection, successful adapter init, successful IRQ registration, successful SCSI host allocation/addition/scan, and sensible controller info from the proc show path.

Functional validation should cover logical-drive inquiry, test-unit-ready, read-capacity, mode-sense, READ/WRITE 6 and 10, queue depth setup, large SG breakup and continuation, physical-bus DCDB command serialization, pass-through controller-count and user command paths, immediate and non-immediate pass-through completion, firmware/BIOS flash error paths with safe test images or mocks, and reboot/remove cache flush.

Error-path validation should cover queue full behavior, aborting commands still on wait queues, reset with successful flush, reset requiring physical adapter reset, failed reset marking the controller offline, status mapping for timeouts, no-connect, underrun, recovered errors, check condition sense copy, shared/spurious interrupts, init failure cleanup, hotplug remove, and module unload.
