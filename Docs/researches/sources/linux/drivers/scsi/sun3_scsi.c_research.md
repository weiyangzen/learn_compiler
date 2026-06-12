# Research: sources/linux/drivers/scsi/sun3_scsi.c

## Purpose
`sun3_scsi.c` is a Sun-3 NCR5380 SCSI platform driver with custom DMA support. The same implementation supports onboard Sun3 SCSI and, when compiled with `SUN3_SCSI_VME`, VME SCSI boards. It supplies platform-specific register access, DMA setup/finish, interrupt dispatch, probe/remove, and SCSI host template glue around the generic `NCR5380` core.

## Important APIs/Data Structures
Hardware descriptions are `struct sun3_dma_regs` for DMA/FIFO/CSR registers and `struct sun3_udc_regs` for onboard UDC DMA descriptors. Global DMA state tracks the mapped DVMA address/count, active setup command, and last residual. NCR5380 integration is controlled through preprocessor mappings such as `NCR5380_read`, `NCR5380_write`, `NCR5380_queue_command`, `NCR5380_dma_xfer_len`, and DMA setup/residual hooks before including `NCR5380.h` and `NCR5380.c`.

The SCSI host template `sun3_scsi_template` exports queue, abort, reset, info, queue depth, SG size, DMA boundary, and per-command private size. Module parameters override `can_queue`, `cmd_per_lun`, `sg_tablesize`, and host ID.

## Control Flow
The platform probe obtains IRQ and memory resources. On VME builds it scans up to two resource pairs, maps VME16 memory, and probes CSR behavior; on onboard builds it maps MMIO and allocates DVMA memory for UDC registers. It allocates a `Scsi_Host`, initializes NCR5380 state, requests IRQ, initializes DMA CSR/FIFO registers, programs the VME interrupt vector if applicable, maybe resets the SCSI bus, adds the host, stores driver data, and scans.

Interrupt handling reads the DMA CSR, disables VME DMA when configured, reports bus/conflict errors, and delegates SCSI/DMA interrupts to `NCR5380_intr`. DMA setup maps the user buffer into DVMA or VME DVMA, resets FIFO/UDC state, sets transfer direction, and programs either VME address/count registers or onboard UDC chain registers. DMA finish computes residuals, drains or repairs FIFO leftover bytes for reads, unmaps DVMA, clears register state, and resets FIFO/UDC direction.

## Dependencies
The file depends on platform devices, m68k/Sun3 I/O helpers, DVMA mapping APIs, IRQ handling, block passthrough detection, and the generic NCR5380 core. VME support depends on `sun3_map_test`, `sun3_ioremap`, VME page types, and VME DVMA conversions.

## Integration Points
The driver registers via `module_platform_driver_probe`, so runtime unbind is intentionally not supported; remove is marked exit-only. It integrates with the SCSI midlayer through the NCR5380 callback names and `scsi_host_template`. `sun3_scsi_vme.c` reuses this file by defining `SUN3_SCSI_VME` before including it, which changes names, probing, DMA programming, and module alias.

## Risks
Most state is global, so the TODO about multiple Sun3 VME boards is real: this implementation is not structured for multiple concurrent controllers. DMA completion is very timing- and register-order-sensitive, especially FIFO residue repair on odd reads. VME and onboard code paths are compile-time variants; fixes in one can subtly break the other. Including `NCR5380.c` directly means macro definitions must remain consistent.

## Test/Build Signals
Build signals include successful compilation for Sun3 onboard and VME variants with NCR5380 support and m68k DVMA headers. Runtime signals include platform probe success, IRQ allocation, clean `NCR5380_init`, `scsi_add_host`, and host scan. Hardware tests should cover small transfers below `DMA_MIN_SIZE`, DMA reads/writes including odd sizes, bus reset, VME resource probing, FIFO timeout/error logs, and module parameter overrides.
