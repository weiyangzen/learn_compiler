# Research: sources/linux/drivers/scsi/arm/oak.c

## Purpose
Implements the Oak 16-bit SCSI expansion-card driver using the generic NCR5380 core with simple memory-mapped register access and rudimentary pseudo-DMA helpers.

## Important APIs/Data Structures
The driver binds NCR5380 through macros for register read/write, pseudo-DMA receive/send setup, queue command, and info functions before including `../NCR5380.h` and `../NCR5380.c`. Host private state is `struct NCR5380_hostdata`. `oakscsi_template` wires NCR5380 queueing and EH callbacks into the SCSI mid-layer.

## Control Flow
`oakscsi_probe()` requests expansion-card resources, allocates a SCSI host, maps the MEMC resource, sets `host->irq = NO_IRQ`, initializes the NCR5380 core with DMA fixup/late setup flags, maybe resets the bus, adds the host, and scans. The NCR5380 core calls `oakscsi_pread()` for pseudo-DMA reads; it polls a status word, reads 128-word chunks from the data register, and handles byte tails. `oakscsi_pwrite()` currently logs and spins forever, indicating write support is effectively nonfunctional in this source.

## Dependencies
Depends on Acorn expansion-card APIs, memory-mapped I/O, SCSI host APIs, and the generic NCR5380 core included by source. It does not use IRQs and relies on the NCR5380 core's no-IRQ behavior.

## Integration Points
Registers an `ecard_driver` for `MANU_OAK/PROD_OAK_SCSI`. Integrates through `scsi_host_alloc()`, `NCR5380_init()`, `scsi_add_host()`, and `scsi_scan_host()`. Proc name is `oakscsi`.

## Risks
`oakscsi_pwrite()` contains an infinite loop, so write operations through that path can hang the host. The driver has no IRQ and limited timeout handling. Pseudo-DMA read tail handling decrements length twice and needs careful scrutiny for odd-length transfers. Direct inclusion of `NCR5380.c` means macro bindings must stay aligned with the generic core expectations.

## Test/Build Signals
Build requires NCR5380 and Acorn expansion-card support. Runtime testing should be read-focused unless write support is fixed, and should verify no-IRQ polling, bus reset/scan behavior, pseudo-DMA reads, and safe remove/unmap sequencing.
