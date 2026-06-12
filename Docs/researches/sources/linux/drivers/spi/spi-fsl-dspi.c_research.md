# Research: sources/linux/drivers/spi/spi-fsl-dspi.c

## Purpose
`spi-fsl-dspi.c` implements the Freescale/NXP DSPI controller driver for multiple SoC families. It supports host and target modes, XSPI FIFO command mode, DMA mode, optional IRQ or polling completion, GPIO chip selects, per-device CTAR timing, and platform-data fallback for ColdFire.

## Important APIs/Data Structures
`struct fsl_dspi` stores controller state, regmaps, IRQ, clock, active message/transfer/chip data, TX/RX pointers, transfer length/progress, command word, device type data, completion, optional DMA state, operational word conversion callbacks, and PUSHR command/data offsets. `struct fsl_dspi_devtype_data` selects transfer mode, max clock factor, FIFO size, and regmap config. `struct fsl_dspi_dma` owns DMA channels, coherent-ish buffers, descriptors, completions, and buffer size. `struct chip_data` caches CTAR mode/timing bits for each SPI device.

## Control Flow
Probe allocates host or target based on `spi-slave`, reads chip-select count and devtype data, maps registers into regmaps, gets the clock, initializes MCR/RSER, requests IRQ if present, requests DMA for DMA-mode devices, and registers the controller. Setup computes PCS-to-SCK and SCK-to-PCS delays, baud prescalers, optional S32G MTF mode, CPOL/CPHA/LSB settings, and stores CTAR bits.

Each message clears FIFOs/status, asserts GPIO CS if needed, builds a PUSHR command according to `cs_change`, initializes TX/RX pointers and length, then runs either DMA or XSPI FIFO transfer. XSPI mode accelerates 8- or 16-bit transfers into 16- or 32-bit operational frames when possible, writes command/data FIFOs, and reads POPR on each completion interrupt or poll. DMA mode fills a software buffer with PUSHR words, issues RX before TX, waits for completions, and converts received words back into the caller's buffer.

## Dependencies
The driver depends on clocks, DMA engine, regmap, IRQs, GPIO descriptors, pinctrl PM, device tree matching, and `linux/spi/spi-fsl-dspi.h` platform data.

## Integration Points
The OF table maps many Freescale/NXP compatibles to device type records. SPI core callbacks are `setup`, `cleanup`, `transfer_one_message`, and `target_abort`. DMA channels are named `"rx"` and `"tx"`. Regmap range tables encode SoC-specific register accessibility, including S32G variants.

## Risks
The driver has complex data packing rules for 8-on-16, 8-on-32, and 16-on-32 acceleration; mistakes can corrupt byte order or progress accounting. Some SoCs avoid DMA because of erratum A-011218. Poll mode spins on status with a fixed retry count. Target DMA abort must terminate both channels and clear FIFOs. S32G high-speed MTF mode alters clock calculations and CTAR DBR behavior.

## Test/Build Signals
Build requires DSPI platform support, regmap, and optional DMA. Runtime signals include successful controller registration, no FIFO underflow/overflow messages, DMA completion within three seconds, and correct behavior with and without IRQ. Tests should cover all supported bits-per-word ranges, odd-length buffers, GPIO and native CS, `cs_change`, target abort, suspend/resume, DMA-mode VF610/MCF/S32G-target, and XSPI-mode Layerscape/S32G devices.
