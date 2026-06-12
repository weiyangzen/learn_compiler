# Research: sources/linux/drivers/scsi/myrs.h

## Purpose
`myrs.h` is the private firmware and hardware interface header for `myrs.c`, the Mylex DAC960 V2 SCSI-interface RAID driver. It defines the packed mailbox ABI, controller/logical/physical device data returned by firmware, command/status structures, controller-private state, DMA helpers, and GEM/BA/LP register maps.

## Important APIs/data structures
- Driver constants: `MYRS_MAILBOX_TIMEOUT`, `MYRS_DCMD_TAG`, `MYRS_MCMD_TAG`, `MYRS_LINE_BUFFER_SIZE`, `MYRS_SG_LIMIT`, `MYRS_MAX_CMD_MBOX`, `MYRS_MAX_STAT_MBOX`, `MYRS_DCDB_SIZE`, and `MYRS_SENSE_SIZE`.
- Firmware operation enums:
  - `enum myrs_cmd_opcode`
  - `enum myrs_ioctl_opcode`
  - `enum myrs_devstate`
  - `enum myrs_raid_level`
  - `enum myrs_stripe_size`
  - `enum myrs_cacheline_size`
  - `enum myrs_opdev`
- Firmware status values: `MYRS_STATUS_SUCCESS`, `MYRS_STATUS_FAILED`, `MYRS_STATUS_DEVICE_BUSY`, `MYRS_STATUS_DEVICE_NON_RESPONSIVE`, `MYRS_STATUS_DEVICE_NON_RESPONSIVE2`, and `MYRS_STATUS_RESERVATION_CONFLICT`.
- Firmware reply and operation structures:
  - `struct myrs_ctlr_info`: 1024-byte controller information block with bus/controller identity, firmware/hardware revision, vendor data, logical/physical counts, target topology, memory/cache data, CPU data, error counters, long-running activity flags, and runtime rates.
  - `struct myrs_ldev_info`: logical-device state, RAID level, cache policy, operation flags, size, inquiry data, and progress LBAs.
  - `struct myrs_pdev_info`: physical-device topology, state, negotiated link data, error counters, size, inquiry data, and progress LBAs.
  - `struct myrs_fwstat` and `struct myrs_event` for health polling and event consumption.
  - `struct myrs_devmap` for physical-to-logical translation.
- Command structures:
  - `struct myrs_cmd_ctrl`
  - `struct myrs_cmd_tmo`
  - `struct myrs_pdev`
  - `struct myrs_ldev`
  - `struct myrs_sge`
  - `union myrs_sgl`
  - `union myrs_cmd_mbox`
  - `struct myrs_stat_mbox`
  - `struct myrs_cmdblk`
- Driver state:
  - `struct myrs_hba`: MMIO/PCI/SCSI ownership, monitor state, DMA pools, mailbox rings, singleton direct/monitor command blocks, firmware status DMA buffer, controller info cache, and event buffer.
  - `struct myrs_privdata`: hardware variant hooks for init, IRQ handling, and MMIO aperture sizing.
- MMIO helper: `dma_addr_writeql()` writes a `dma_addr_t` as two 32-bit MMIO writes for hardware mailbox setup.

## Control flow
- The header describes the data flow used by `myrs.c`: allocate coherent command/status mailbox rings, pass their addresses to firmware with a `set_mbox` command, then queue commands by writing `union myrs_cmd_mbox` entries and notifying the controller.
- `union myrs_cmd_mbox` provides typed views for common IOCTLs, SCSI-10 commands, long-CDB SCSI commands, controller info, logical/physical device info, event reads, state changes, consistency checks, memory mailbox setup, and generic device operations.
- `struct myrs_stat_mbox` entries are firmware-written completions keyed by command ID; the implementation maps IDs `1` and `2` to direct/monitor commands and higher IDs to SCSI request tags.
- `struct myrs_hba` ties together the hardware callbacks, mailbox cursor state, DMA pools, and SCSI/PCI ownership required for probe, queueing, interrupt completion, monitoring, and cleanup.
- GEM, BA, and LP register constants define the hardware-specific doorbell, interrupt, mailbox, command status, and error status access pattern selected by PCI driver data.

## Dependencies
- Linux kernel basic types and APIs: `u64`, `u32`, `dma_addr_t`, `phys_addr_t`, `bool`, `struct completion`, `struct mutex`, `spinlock_t`, `struct pci_dev`, `struct Scsi_Host`, `struct workqueue_struct`, `struct delayed_work`, `struct dma_pool`, and `irq_handler_t`.
- Kernel MMIO APIs through `readb/readw/readl` and `writeb/writel` users in the implementation and in `dma_addr_writeql()`.
- DAC960 V2 firmware ABI stability; the packed structs and byte comments are contract definitions.
- SCSI and RAID class code in `myrs.c` consumes these structures for discovery, I/O, sysfs, and RAID status reporting.

## Integration points
- Included directly by `myrs.c` after Linux and SCSI headers.
- Provides all mailbox formats used by firmware IOCTL helper functions and by the SCSI command fast path.
- Provides register maps for the three supported controller families, allowing the implementation to install per-family `write_cmd_mbox`, `get_cmd_mbox`, `disable_intr`, and `reset` callbacks.
- Bridges firmware device identity to SCSI addressing through `struct myrs_pdev`, `struct myrs_ldev`, and `struct myrs_devmap`.
- Supplies the cached controller and device data that sysfs and RAID class callbacks display to userspace.

## Risks
- Packed bitfields and enum widths are ABI-sensitive. Any change to packing, signedness, field order, or type width can break command mailbox interpretation.
- `MYRS_MAX_CMD_MBOX` and `MYRS_MAX_STAT_MBOX` size coherent rings; queue-depth code must reserve tags for `MYRS_DCMD_TAG` and `MYRS_MCMD_TAG`.
- `MYRS_SENSE_SIZE` is only 14 bytes even though Linux SCSI sense buffers are larger; command completion must respect `sense_len` and avoid over-copying.
- `union myrs_sgl` has both inline and external-SG encodings; implementation code must set `add_sge_mem` and lengths consistently when more than two SG entries are used.
- `struct myrs_hba` stores callback pointers with `void __iomem *` signatures; all callers must pass MMIO bases consistently.
- Firmware-reported counts and sizes in `struct myrs_ctlr_info` drive SCSI host limits; bad values can affect discovery bounds, queue depth, and scatter/gather setup.

## Test/build signals
- Build signal: `myrs.c` should compile cleanly against this header with no incompatible pointer-type warnings for hardware callbacks or IRQ handlers.
- Layout signal: packed command mailbox structures are expected to be 64 bytes and status mailbox entries 8 bytes according to the firmware byte comments.
- Probe signal: `MYRS_IOCTL_SET_MEM_MBOX` should accept command/status mailbox ring addresses and allow subsequent `MYRS_IOCTL_GET_CTLR_INFO` reads.
- I/O signal: mailbox IDs greater than `2` should map to SCSI request tags after subtracting `3`, while IDs `1` and `2` should service direct and monitor command blocks.
- Monitoring signal: `struct myrs_fwstat.next_evseq` and `struct myrs_event` should allow the implementation to drain events and update cached `struct myrs_ldev_info` / `struct myrs_pdev_info` state.
