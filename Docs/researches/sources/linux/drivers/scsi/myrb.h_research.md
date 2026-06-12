# Research: sources/linux/drivers/scsi/myrb.h

## Purpose
`myrb.h` is the shared private interface for the Mylex DAC960 V1/block-firmware SCSI RAID driver. It defines the firmware command opcodes, status values, packed response/request layouts, controller state, mailbox formats, and register maps needed by the implementation that talks to older DAC960/AcceleRAID/eXtremeRAID controllers.

## Important APIs/data structures
- Firmware limits and timing constants: `MYRB_MAX_LDEVS`, `MYRB_MAX_CHANNELS`, `MYRB_MAX_TARGETS`, `MYRB_SCATTER_GATHER_LIMIT`, `MYRB_CMD_MBOX_COUNT`, `MYRB_STAT_MBOX_COUNT`, `MYRB_MAILBOX_TIMEOUT`, and monitor intervals.
- `enum myrb_cmd_opcode`: V1 command set covering extended reads/writes, DCDB passthrough, flush, enquiry, event log, device state, rebuild, consistency check, configuration, firmware image, diagnostics, subsystem, and legacy V2.xx-compatible commands.
- `MYRB_STATUS_*`: 16-bit firmware status values reused across common, I/O, DCDB, device, consistency, configuration, and subsystem commands.
- Packed firmware reply/request structures:
  - `struct myrb_enquiry` and `struct myrb_enquiry2` for controller identity, firmware, logical-drive counts, memory/cache, channel, and background operation status.
  - `struct myrb_ldev_info`, `struct myrb_pdev_state`, `struct myrb_rbld_progress`, `struct myrb_bgi_status`, `struct myrb_error_entry`, and `struct myrb_config2` for logical, physical, rebuild, background init, error, and controller configuration state.
  - `struct myrb_log_entry` for controller event log entries.
  - `struct myrb_dcdb` for direct SCSI command passthrough.
- Mailbox and DMA command objects:
  - `struct myrb_sge`
  - `union myrb_cmd_mbox`
  - `struct myrb_stat_mbox`
  - `struct myrb_cmdblk`
- `struct myrb_hba`: driver-private controller object with geometry, feature flags, PCI/SCSI handles, delayed monitor work, DMA pools, mailbox ring pointers, direct/monitor command blocks, DMA buffers, and hardware callback hooks.
- Hardware interface descriptions for DAC960 LA, PG, and PD controllers, plus `myrb_hw_init_t`, `mbox_mmio_init_t`, and `struct myrb_privdata`.

## Control flow
- This header has no executable control flow, but it encodes the control paths used by the V1 driver.
- A driver allocates `struct myrb_hba`, binds a `struct myrb_privdata` hardware variant, maps controller registers, and fills callback hooks such as `qcmd`, `write_cmd_mbox`, `get_cmd_mbox`, `disable_intr`, and `reset`.
- Command submission is organized around `union myrb_cmd_mbox`; command IDs reserve `MYRB_DCMD_TAG` for direct commands and `MYRB_MCMD_TAG` for monitor commands, while regular SCSI commands use other mailbox IDs.
- Interrupt handling consumes `struct myrb_stat_mbox` completions, matches them back to command blocks by ID, stores firmware status, and completes the blocked direct/monitor path or SCSI command path.
- Periodic monitoring is guided by the primary and secondary monitor intervals and by the HBA flags that request logical-drive, error-table, rebuild, consistency-check, or BGI refresh.

## Dependencies
- Linux kernel types and primitives implied by the structures: `u32`, `dma_addr_t`, `phys_addr_t`, `bool`, `struct pci_dev`, `struct Scsi_Host`, `struct workqueue_struct`, `struct delayed_work`, `struct dma_pool`, `spinlock_t`, `struct completion`, and `struct mutex`.
- PCI MMIO/PIO register access code in the companion implementation uses the LA/PG/PD register offsets and doorbell/status bit definitions from this file.
- Firmware ABI layout depends on packed structs and bitfields matching DAC960 V1 byte-level mailbox and reply formats.

## Integration points
- Included by the V1 Mylex RAID driver implementation rather than by generic SCSI code.
- Bridges SCSI midlayer command blocks to DAC960 V1 command mailbox formats, DCDB passthrough, scatter/gather lists, and status mailbox completions.
- Exposes hardware-variant registration through `struct myrb_privdata`, allowing PCI ID table entries to select the correct init routine, IRQ handler, and MMIO aperture size.
- Shares naming and conceptual structure with `myrs.h`, but targets the older block-firmware command interface rather than the newer SCSI firmware interface.

## Risks
- Packed bitfield layouts are firmware ABI: changing field order, type widths, packing, or enum sizes can corrupt controller commands or misread controller status.
- Many status constants reuse numeric values with context-specific meanings; callers must interpret statuses according to the command class.
- `struct myrb_hba` mixes lifetime-sensitive resources including DMA memory, MMIO mappings, IRQ state, workqueues, and SCSI host state, so teardown ordering is critical in implementation code.
- Register definitions differ across LA, PG, and PD families; using the wrong `struct myrb_privdata` would poke incorrect offsets or invert mailbox-full/init-done semantics.
- Command and status mailbox counts are fixed interface assumptions; queue-depth changes in implementation must preserve the direct and monitor command reservations.

## Test/build signals
- Build signal: implementation files including `myrb.h` must compile with packed firmware layouts, kernel SCSI, PCI, DMA, workqueue, and interrupt definitions available.
- Runtime probe signal: a V1 driver should select LA/PG/PD private data, initialize the hardware mailbox interface, allocate command/status mailbox rings, and populate `struct myrb_hba`.
- Runtime I/O signal: successful direct/monitor commands use IDs `1` and `2`; SCSI commands complete through status mailboxes with valid `MYRB_STATUS_*` values.
- Monitoring signal: enquiry, event log, rebuild, consistency, BGI, and error-table buffers in `struct myrb_hba` are updated without DMA mapping or packing warnings.
