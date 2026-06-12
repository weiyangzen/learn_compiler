# Research: sources/linux/drivers/scsi/nsp32.c

## Purpose
`nsp32.c` implements the Linux SCSI low-level driver for Workbit NinjaSCSI-32Bi/UDE PCI and CardBus adapters. It registers a `pci_driver`, creates a `Scsi_Host`, programs the NinjaSCSI ASIC, handles AutoSCSI interrupts, builds bus-master scatter-gather tables, negotiates synchronous transfers, reads adapter EEPROM policy, and exposes host status through the SCSI proc/show-info hook.

## Important APIs/Data Structures
- Module parameters: `trans_mode`, `auto_param`, and `disc_priv` steer transfer negotiation, Auto Parameter use, and disconnect behavior.
- `nsp32_pci_table` maps supported PCI vendor/device IDs to model constants from `nsp32.h`.
- `nsp32_template` is the `scsi_host_template` binding `queuecommand`, `show_info`, `info`, release, and error-handler callbacks.
- `nsp32_hw_data` is per-host state copied from the probe staging object, then expanded with DMA memory, target/LUN state, current command, register bases, and sync tables.
- `nsp32_lunt`, `nsp32_target`, `nsp32_sgtable`, and `nsp32_autoparam` are the core hardware-facing command, target negotiation, SG DMA, and Auto Parameter records.
- `nsp32_sync_table_40M`, `nsp32_sync_table_20M`, and `nsp32_sync_table_pci` translate SCSI SDTR period/offset values into chip period, ACK width, and sampling values.

## Control Flow
PCI entry starts in `nsp32_probe()`: it enables the device, captures BAR/IRQ/MMIO resources into the global staging `nsp32_data_base`, maps BAR1, enables bus mastering, and delegates to `nsp32_detect()`. `nsp32_detect()` allocates the SCSI host, initializes hostdata, selects a clock/sync table, allocates coherent DMA for Auto Parameter and per-LUN SG tables, initializes all target and LUN state, loads EEPROM speed limits, initializes hardware, resets the SCSI bus, requests IRQ and I/O region ownership, adds the host, scans the bus, and stores the host in PCI drvdata.

Command submission enters `nsp32_queuecommand_lck()`. The driver permits only one active `CurrentSC`, rejects invalid target/LUN values, initializes per-command private status and residual length, sets current target/LUN pointers, maps the request SG list through `nsp32_setup_sg_table()`, builds IDENTIFY and optional SDTR messages, and starts selection through either Auto Parameter mode or direct AutoSCSI programming. Selection writes CDB, message, target ID, sync registers, SGT address, and transfer control before checking arbitration.

Interrupt flow is centralized in `do_nsp32_isr()`. It masks IRQs, rejects shared interrupts, detects card-disconnect register reads, handles timer and bus reset interrupts, then interprets AutoSCSI execution-phase bits. It completes selection timeouts, records status bytes, clears data residuals after data phases, processes message-in/message-out interrupts, adjusts SG state on bus-free/save-data-pointer paths, and completes commands on command-complete bus-free. FIFO, phase-change, PCI, and BMCNT error interrupts are handled separately.

Message handling uses small helpers for IDENTIFY, NOP, REJECT, and SDTR. `nsp32_msgin_occur()` manually performs REQ/ACK handshakes, handles reselection IDENTIFY, SAVE/RESTORE POINTERS, MESSAGE REJECT, and extended SDTR, then restarts AutoSCSI with suitable flags. `nsp32_analyze_sdtr()` validates period/offset responses, updates target sync registers, replies to target-initiated SDTR, or falls back to async.

Removal and error paths call `scsi_remove_host()`, release IRQ/I/O/MMIO and DMA memory, and drop the host. Error handlers abort the current command or reinitialize/reset the host. Power-management hooks save/disable/restore PCI state and reinitialize/reset hardware on resume.

## Dependencies
This file depends on the Linux PCI, DMA mapping, SCSI mid-layer, interrupt, delay, and I/O APIs. It includes `nsp32.h`, which defines register offsets, bit masks, host state, and inline command private data. It also relies on inline port/MMIO accessors from `nsp32_io.h`, included via the header path. Optional debug functions from `nsp32_debug.c` are compiled when `NSP32_DEBUG` is enabled.

## Integration Points
- PCI core: `pci_register_driver()`, probe/remove, optional suspend/resume, BAR mapping, DMA mask, bus mastering, and drvdata.
- SCSI mid-layer: `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_done()`, error handlers, `DEF_SCSI_QCMD`, command private storage, DMA map/unmap helpers, and host proc/show-info.
- Hardware: direct port I/O and MMIO register programming for IRQ control, AutoSCSI sequencer, bus monitor/control, FIFO/SG DMA, EEPROM bit-banging, and SCSI bus reset.
- Build integration is through the parent SCSI low-level Makefile/Kconfig for the `nsp32` PCI driver, not through the PCMCIA subdirectory files in this work item.

## Risks
- The driver is single-command (`can_queue = 1`) and uses a global probe staging object, so probe sequencing and concurrency assumptions are fragile.
- SG entries over 64 KiB are rejected after DMA mapping; the error path must keep DMA/unmap state correct.
- Several TODO/commented PIO/MMIO transfer paths remain incomplete; bus-master mode is the practical path.
- Message and SDTR parsing is SCSI-2 oriented, with explicit comments about incomplete SPI-3/LUN and WDTR support.
- EEPROM policy parsing supports only known Workbit/Logitec/Melco variants; unknown EEPROMs fall back to defaults.
- Hardware handshakes use busy waits and timeouts, so lock hold time and interrupt latency are important.

## Test/Build Signals
Successful build requires the SCSI, PCI, DMA, and ioport APIs plus the register/type definitions in `nsp32.h`. Runtime test signals include module load messages, `scsi_scan_host()` discovery, `/proc`/show-info SDTR output, interrupt-driven command completion, host reset success, and suspend/resume reinitialization. Negative test signals are selection timeouts, bus reset interrupts, card-disconnect `0xffff` reads, SG entry size rejection, and unexpected bus-free warnings.
