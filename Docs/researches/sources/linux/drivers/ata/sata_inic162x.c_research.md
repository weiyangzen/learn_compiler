# Research: sources/linux/drivers/ata/sata_inic162x.c

## Purpose
This file implements a libata driver for Initio 162x SATA controllers, but it also carries a strong warning that the driver is broken and prone to data corruption. Functionally, it uses the controller's IDMA engine for most commands, custom hardreset logic, and explicit interrupt/error handling for a two-port PCI/CardBus-capable controller.

## Important APIs/data structures
- Warning comments at the top are part of the operational contract: this driver is considered unsafe for production use.
- Controller packet structures: `struct inic_cpb`, `struct inic_prd`, `struct inic_pkt`.
- Private state: `struct inic_host_priv` and `struct inic_port_priv`.
- Low-level helpers: `inic_port_base()`, `inic_reset_port()`, `inic_stop_idma()`, `init_port()`, and `init_controller()`.
- SCR accessors `inic_scr_read()` / `inic_scr_write()`.
- Interrupt paths: `inic_host_err_intr()`, `inic_host_intr()`, and top-level `inic_interrupt()`.
- Command path: `inic_check_atapi_dma()`, `inic_fill_sg()`, `inic_qc_prep()`, `inic_qc_issue()`, `inic_tf_read()`, `inic_qc_fill_rtf()`.
- Error/recovery path: `inic_freeze()`, `inic_thaw()`, `inic_check_ready()`, `inic_hardreset()`, `inic_error_handler()`, `inic_post_internal_cmd()`.
- `inic_init_one()`: picks PCI vs CardBus MMIO BAR, initializes controller state, and activates the host.

## Control flow
Probe allocates an ATA host and host-private state, emits a runtime alert warning that support is disabled by default due to corruption issues, enables the PCI device, maps whichever MMIO BAR is valid, saves `HOST_CTL`, configures a 32-bit DMA mask, initializes the controller with `init_controller()`, and activates the host with a shared IRQ handler. Port startup allocates coherent memory for one packet block and one CPB lookup table, then initializes the port registers. For each command, `inic_qc_prep()` builds a CPB plus PRD list, optionally prepending an ATAPI CDB PRD, and points the CPB table at the packet. `inic_qc_issue()` kicks the IDMA engine. Interrupt handling reads and clears per-port status, routes errors through `inic_host_err_intr()`, completes successful IDMA transfers, or logs spurious cases. Error handling resets the port and falls back to libata standard recovery. Hardreset uses a controller-specific ATA reset bit rather than generic SRST/SControl because only that mechanism yields a valid signature.

## Dependencies
- PCI MMIO mapping, including alternate BAR handling for CardBus.
- libata SATA port infrastructure and generic error-handling helpers.
- Coherent DMA memory allocation and 32-bit DMA addressing.
- ATA protocol helpers, ATAPI command classification, and SCR semantics.

## Integration points
- Registered as PCI driver `sata_inic162x` for `PCI_VDEVICE(INIT, 0x1622)`.
- Uses `ata_host_activate()` with a custom IRQ handler rather than generic BMDMA registration.
- Supports both ports through one controller-global interrupt/status block.
- Resume path reinitializes the controller after full suspend and then resumes the host.

## Risks
- The file explicitly documents common data corruption and broken support status; that is the dominant risk.
- Result taskfile reporting is acknowledged as incomplete or bogus except for status/error.
- The controller is described as eccentric and easy to lock up, and the driver includes many hard resets and port resets to recover.
- ATAPI DMA policy is selective and uses PIO protocol for many operations even though the IDMA engine still moves data.

## Test/build signals
- Probe emits an alert-level message warning about corruption issues.
- SCSI template clamps `max_segment_size` below 64 KiB to avoid a controller lockup on exact 65536-byte PRDs.
- PM resume explicitly reruns `init_controller()` when waking from suspend, signaling register state loss is expected.
