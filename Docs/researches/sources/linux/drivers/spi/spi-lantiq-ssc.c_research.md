# Research: sources/linux/drivers/spi/spi-lantiq-ssc.c

## Purpose
`spi-lantiq-ssc.c` implements a platform SPI host driver for the Lantiq/Intel SSC controller used on Danube/Falcon/xRX/Lightning Mountain SoCs. It registers a `spi_controller`, programs SSC clocking, FIFO, chip-select, and interrupt registers, then drives transfers through TX/RX FIFOs.

## Important APIs/data structures
- `struct lantiq_ssc_spi` is the controller state: register base, gate/FPI clocks, selected hardware config, transfer pointers/counts, FIFO sizes, speed/word-size cache, spinlock, ordered workqueue, and SPI controller pointer.
- `struct lantiq_ssc_hwcfg` abstracts SoC interrupt layout and FIFO mask differences through `cfg_irq`, `irnen_r`, `irnen_t`, status/clear registers, and `irq_ack`.
- SPI controller callbacks include `lantiq_ssc_setup`, `lantiq_ssc_set_cs`, `lantiq_ssc_prepare_message`, `lantiq_ssc_unprepare_message`, `lantiq_ssc_transfer_one`, and `lantiq_ssc_handle_err`.
- Register helpers `lantiq_ssc_readl`, `lantiq_ssc_writel`, and `lantiq_ssc_maskl` encapsulate MMIO access.

## Control flow
Probe allocates a host, resolves OF match data, maps MMIO, configures IRQs through the SoC-specific `cfg_irq`, enables clocks, reads `num-cs` and `base-cs`, initializes FIFO/controller registers, creates an ordered workqueue, reads FIFO sizes from `LTQ_SPI_ID`, and registers the controller. Message preparation switches to config mode, applies CPOL/CPHA, and returns to active mode. Each transfer reprograms speed and bits-per-word when changed, enables TX/RX sides according to buffers, primes the TX FIFO or RX request count, and returns transfer length to the SPI core. IRQ handlers drain/fill FIFOs, queue completion work when done, or mark the current message `-EIO` on hardware errors. The work item waits for `LTQ_SPI_STAT_BSY` to clear before finalizing the transfer.

## Dependencies
The driver depends on platform devices, OF match data, clocks, interrupts, workqueues, spinlocks, MMIO accessors, and the SPI core. Source-visible module wiring uses `module_platform_driver(lantiq_ssc_driver)`, `MODULE_DEVICE_TABLE(of, lantiq_ssc_match)`, and `MODULE_ALIAS("platform:spi-lantiq-ssc")`.

## Integration points
Device-tree compatibles are `lantiq,ase-spi`, `lantiq,falcon-spi`, `lantiq,xrx100-spi`, and `intel,lgm-spi`. It supports internal CS lines plus GPIO descriptors, `SPI_CPOL`, `SPI_CPHA`, `SPI_LSB_FIRST`, `SPI_CS_HIGH`, `SPI_LOOP`, 2-8/16/32 bits-per-word, and platform aliases through `MODULE_ALIAS("platform:spi-lantiq-ssc")`.

## Risks
RX-only mode has special 32-bit FIFO semantics and partial-byte handling, so off-by-one RXBV interpretation can corrupt tail bytes. Completion depends on a busy-wait work item after the final FIFO interrupt, making speed/timeouts sensitive. Full-duplex receive waits until RX fill equals the most recent TX fill level, which can spin if hardware status is inconsistent. Internal CS arithmetic depends on `base-cs`; bad DT values can produce invalid bit shifts.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF device table export, module metadata, and no unresolved references to SoC-specific IRQ configurators. Runtime signals include the probe `dev_info` line reporting revision, TX/RX FIFO sizes, and DMA support, plus error logs for receive/transmit underflow, overflow, abort, and mode errors. SPI loopback or spidev transfers should exercise FIFO fill/drain paths and timeout recovery.
