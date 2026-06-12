# Research: sources/linux/drivers/scsi/arm/cumana_1.c

## Purpose
Implements the Cumana 16-bit SCSI-1 expansion-card driver using the generic NCR5380 core, with card-specific register access and pseudo-DMA transfer routines.

## Important APIs/Data Structures
The driver configures the NCR5380 core through macros before including `../NCR5380.h` and `../NCR5380.c`. It defines `NCR5380_read`, `NCR5380_write`, DMA setup hooks, interrupt symbol names, and one private implementation field `unsigned ctrl`. `cumanascsi_template` exposes NCR5380 queueing and EH handlers, with `struct NCR5380_cmd` command-private data. Pseudo-DMA helpers `cumanascsi_pread()` and `cumanascsi_pwrite()` move data through the card MEMC aperture while polling status bits.

## Control Flow
`cumanascsi1_probe()` requests resources, allocates a SCSI host, maps IOCSLOW control/register space and MEMC pseudo-DMA space, initializes the NCR5380 core with DMA fixup/late DMA flags, optionally resets the bus, writes initial card control state, requests the IRQ, adds the host, and scans devices. NCR5380 core callbacks use `cumanascsi_read()`/`write()` to temporarily select register access via the board control register, and pseudo-DMA routines switch control modes for bulk word transfers followed by byte tails. Removal unregisters the host, frees IRQ, exits NCR5380, unmaps regions, and releases resources.

## Dependencies
Depends on Acorn expansion-card APIs, memory-mapped I/O, SCSI host APIs, and the shared Linux NCR5380 core included as source. It relies on NCR5380 macros to bind the generic core to Cumana-specific hardware.

## Integration Points
Registers an `ecard_driver` for `MANU_CUMANA/PROD_CUMANA_SCSI_1`. Integrates with the SCSI mid-layer through `scsi_host_alloc()`, `NCR5380_init()`, `request_irq()`, `scsi_add_host()`, and `scsi_scan_host()`. Card-specific proc name is `CumanaSCSI-1`.

## Risks
The pseudo-DMA loops poll status bits and may return `-1` on interrupt/error before all bytes move. Control register sequencing is fragile because register and DMA access modes share the same card port. The file includes `NCR5380.c` directly, so macro definitions must be correct before inclusion. Host private data is cast through `priv(host)` and depends on NCR5380 layout.

## Test/Build Signals
Build requires the NCR5380 core source and Acorn expansion-card support. Runtime tests should confirm both mapped regions are valid, IRQ delivery reaches `cumanascsi_intr`, pseudo-DMA read/write paths handle aligned bulk and byte-tail transfers, `NCR5380_maybe_reset_bus()` completes, and the SCSI scan finds devices.
