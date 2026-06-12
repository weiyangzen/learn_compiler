# Research: sources/linux/drivers/spi/spi-pxa2xx-dma.c

## Purpose

This file provides DMA engine support for the shared PXA2xx SSP SPI core. It prepares DMA slave descriptors for TX and RX, starts/stops DMA transfers, detects overrun errors, and releases requested DMA channels.

## Important APIs/data structures

- The file operates on `struct driver_data` and `struct pxa2xx_spi_controller` from `spi-pxa2xx.h`.
- `pxa2xx_spi_dma_prepare_one()` builds a `dma_slave_config` and a slave SG descriptor for either `DMA_MEM_TO_DEV` or `DMA_DEV_TO_MEM`.
- `pxa2xx_spi_dma_prepare()` prepares both TX and RX descriptors and attaches the completion callback to the RX descriptor.
- `pxa2xx_spi_dma_start()` issues RX then TX pending requests and marks `dma_running`.
- `pxa2xx_spi_dma_transfer()` is called from the core interrupt handler to detect SSP receive overrun during DMA.
- `pxa2xx_spi_dma_setup()` requests compatible slave channels using platform-provided DMA filter and parameters.
- `pxa2xx_spi_dma_release()` terminates and releases channels.

## Control flow

The PXA2xx core calls `pxa2xx_spi_dma_setup()` during probe if DMA is enabled in controller info. That function obtains TX and RX channels from the DMA engine using the controller's filter, `tx_param`, `rx_param`, and device names `"tx"`/`"rx"`.

For a DMA-mapped SPI transfer, the core calls `pxa2xx_spi_dma_prepare()`. The helper configures bus width from `drv_data->n_bytes`, points the peripheral address at `SSDR`, selects maxburst from platform data, prepares TX and RX SG descriptors, installs `pxa2xx_spi_dma_callback()` on RX completion, and submits both descriptors.

`pxa2xx_spi_dma_start()` issues pending RX then TX DMA and sets the atomic `dma_running` flag. Completion funnels through `pxa2xx_spi_dma_transfer_complete()`, which uses `atomic_dec_and_test()` to avoid double-finalizing a transfer when DMA completion and receive-overrun IRQs race. It clears DMA-related SSP interrupts/status, disables timeout support where applicable, sets message status on error, and finalizes the current SPI transfer.

On error or unprepare, the core can call `pxa2xx_spi_dma_stop()` to clear `dma_running` and synchronously terminate both channels.

## Dependencies

This file depends on the DMA engine API, scatterlists provided by the SPI core, PXA SSP register helpers/macros from `spi-pxa2xx.h`, and controller-specific DMA filter parameters supplied by PCI or platform glue. It assumes full-duplex DMA descriptors, even when the SPI core maps dummy buffers due to controller flags.

## Integration points

- Called exclusively by the PXA2xx core driver in `spi-pxa2xx.c`.
- DMA channel configuration is supplied by `spi-pxa2xx-pci.c` or `spi-pxa2xx-platform.c` through `struct pxa2xx_spi_controller`.
- Exported declarations are in `spi-pxa2xx.h`; the file itself is not a standalone bus driver.
- Completion calls `spi_finalize_current_transfer()` on the current controller.

## Risks

- RX completion is treated as transfer completion; malformed or missing RX DMA can hang or fail the whole transfer.
- Error races between SSP overrun interrupts and DMA callback are explicitly handled by `dma_running`; changes must preserve the single-finalize guarantee.
- DMA slave maxburst and bus width must match the SSP variant and platform DMA controller.
- Missing TX or RX channel disables DMA in the core, changing performance behavior.

## Test/build signals

Build requires DMA engine and PXA2xx SSP definitions. Runtime signals include successful DMA channel acquisition during core probe, successful descriptor preparation for mapped transfers, transfer finalization from RX DMA callback, and correct fallback/error behavior when overrun causes `msg->status = -EIO`.
