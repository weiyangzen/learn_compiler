# Research: sources/linux/drivers/spi/spi-fsl-lpspi.c

## Purpose
`spi-fsl-lpspi.c` implements the Freescale/NXP Low Power SPI controller for i.MX7ULP, i.MX93, and S32G-family hardware. It supports host and target modes, runtime PM, interrupt-driven PIO, optional DMA, FIFO sizing from hardware, and device-specific prescaler/chip-select quirks.

## Important APIs/Data Structures
`struct fsl_lpspi_data` stores device/MMIO/clock state, target-mode flags, current TX/RX buffers and typed accessors, remaining byte count, FIFO sizes, current `lpspi_config`, PIO and DMA completions, DMA enable state, abort flag, and devtype data. `struct lpspi_config` stores bits per word, chip select, prescale, mode, requested speed, and effective speed. `struct fsl_lpspi_devtype_data` controls maximum prescale and whether chip-select count is queried from hardware.

## Control Flow
Probe allocates host or target, maps registers, requests an IRQ with `IRQF_NO_AUTOEN`, gets `per` and `ipg` clocks, enables runtime PM, reads FIFO and chip-select capabilities, installs SPI callbacks, attempts DMA channel setup, enables IRQ only for PIO fallback, and registers the controller. Transfer hardware preparation resumes runtime PM and unprepare autosuspends it.

Message preparation configures the first transfer, decides preliminary DMA use, writes TCR, disables interrupts, clears FIFOs/status, and marks the first byte. Each transfer recomputes configuration, sets bitrate, watermarks, CFGR1, CR, and DMA enable bits, writes TCR, then runs DMA or PIO. PIO fills TX FIFO, handles IRQs to drain RX/refill TX or wait for frame completion, and completes on FCF. DMA configures bus width and TDR/RDR addresses, submits RX then TX SG descriptors, waits for completions or target abort, and resets hardware.

## Dependencies
The driver depends on clocks, runtime PM, platform resources, IRQs, DMA engine, scatter-gather mapping supplied by SPI core, pinctrl PM, OF matching, and SPI core host/target APIs.

## Integration Points
OF compatibles select i.MX7ULP, i.MX93, or S32G behavior. DMA channels are named `"tx"` and `"rx"`. The controller advertises mandatory RX and TX, 8- to 32-bit words, CPOL/CPHA/CS_HIGH, target abort, and GPIO descriptors only in host mode.

## Risks
The computed `effective_speed_hz` expression appears sensitive to operator ordering and should be checked against intended prescaler math. DMA is selected whenever channels exist and bytes-per-word is 1, 2, or 4, so odd transfer lengths with larger word sizes rely on SPI core validation/mapping. Target abort races must complete both PIO and DMA waiters. IRQ is requested disabled and only enabled for PIO fallback, while DMA mode relies on DMA callbacks.

## Test/Build Signals
Build requires LPSPI platform support, runtime PM, and optional DMA. Runtime checks include FIFO sizes from PARAM, DMA fallback warnings only when expected, no PIO completion timeout, and correct PM autosuspend. Tests should cover PIO fallback, DMA SG transfers, host and target abort, `fsl,spi-only-use-cs1-sel`, i.MX93 prescale limit, S32G chip-select query, 8/16/32-bit words, and suspend/resume.
