# Research: sources/linux/drivers/ata/pata_ep93xx.c

## Purpose
`pata_ep93xx.c` is a full custom libata host driver for the Cirrus EP93xx on-chip IDE block. It replaces most of libata's stock SFF register accesses with controller-specific read/write waveforms, software-timed PIO cycles, custom soft-reset logic, and DMAengine-backed UDMA transfers using SoC-specific MMIO registers.

## Important APIs and data structures
- `struct ep93xx_pata_data` stores the platform device, MMIO base, cached ATA timing, IORDY usage flag, physical UDMA FIFO addresses, and RX/TX DMA channels.
- `ep93xx_pata_read()` / `ep93xx_pata_write()` implement the controller's low-level bus waveforms, including t0/t1/t2/t2i timing and optional IORDY extension.
- The driver overrides core SFF operations: taskfile load/read, status reads, command execution, device select, data transfer, FIFO drain, and soft reset.
- `ep93xx_pata_dma_init()`, `ep93xx_pata_dma_start()`, `ep93xx_pata_dma_stop()`, and `ep93xx_pata_dma_status()` wire the controller to generic DMAengine slave channels.
- `ep93xx_pata_softreset()` and related helpers detect present devices manually and classify them after a controller-specific SRST sequence.

## Control flow
1. Probe gets IRQ and MMIO resources, allocates `struct ep93xx_pata_data`, initializes RX/TX DMA channels, clears controller registers, allocates a one-port ATA host, and sets mode masks based on SoC revision.
2. PIO is enabled with safe defaults immediately, and libata host activation uses `ata_bmdma_interrupt()` even though the actual BMDMA hooks are custom.
3. PIO mode changes compute nanosecond-based timings into loop counts for the software delay engine and update the cached timing record.
4. Every taskfile access and PIO data transfer goes through the custom MMIO waveform functions instead of stock ATA register accessors.
5. UDMA operations prepare DMAengine scatter-gather transfers, arm controller UDMA state, report status from `IDEUDMASTS`, and restore PIO mode after completion.

## Dependencies
The file depends on libata but overrides much of the standard SFF layer, and it also depends on DMAengine slave channels, SoC revision matching through `soc_device_match()`, platform resources, and controller-specific MMIO semantics.

## Integration points
This source is deeply integrated with both libata and the EP93xx SoC. It exposes one libata port, but almost every important I/O primitive is replaced. Device tree matching and DMA channel names (`rx`, `tx`) are also integration-critical.

## Risks
The main risk is complexity. Timing-sensitive software I/O loops, manual IORDY waiting, custom reset/classification, and dual DMA channels all have to agree with the hardware manual. A subtle bug can surface as data corruption rather than obvious probe failure. DMA support is only enabled when both channels exist, and even then the supported UDMA ceiling depends on SoC revision.

## Test/build signals
Build signals include device tree matching, clear register init/clear routines, and explicit DMA setup errors. There are no self-tests. High-value validation includes PIO-only boot, UDMA on each supported EP93xx revision, reset/device-detect behavior, and teardown that releases both DMA channels cleanly.
