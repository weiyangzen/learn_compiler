# Research: sources/linux/drivers/mmc/host/mxs-mmc.c

## Purpose
`mxs-mmc.c` implements the Freescale MXS i.MX23/i.MX28 MMC host on top of the MXS SSP block. It translates MMC commands into SSP command/control PIO words and DMA descriptors, supports SD/MMC high-speed modes, SDIO IRQs, CMD23, polling/card-detect logic, regulator enablement, and platform-driver lifecycle for `mxs-mmc`.

## Important APIs and Data Structures
`struct mxs_mmc_host` embeds `struct mxs_ssp` and tracks the current MMC host, request, command, data, bus width, SDIO IRQ state, card-detect quirk, and a spinlock. `mxs_mmc_ops` provides `.request`, `.get_ro`, `.get_cd`, `.set_ios`, and `.enable_sdio_irq`. The command paths are split by MMC command type into `mxs_mmc_bc()`, `mxs_mmc_ac()`, and `mxs_mmc_adtc()`. DMA setup uses MXS DMA-specific flags, `mxs_mmc_prep_dma()`, SSP PIO command words, and scatterlist mapping.

## Control Flow
`mxs_mmc_probe()` allocates the host, maps the SSP registers, enables optional `vmmc`, enables the SSP clock, resets the block, requests the `rx-tx` DMA channel, configures MMC capabilities and limits, parses DT, requests the IRQ, then adds the host. `mxs_mmc_request()` saves the request and starts either the set-block-count command or the main command. Basic and addressed commands submit a small DMA descriptor containing SSP PIO words; ADTC commands first submit the command descriptor and then append a data DMA descriptor. `mxs_mmc_irq_handler()` clears SSP interrupt bits and records command/data errors. DMA completion invokes `mxs_mmc_request_done()`, which reads responses, unmaps data, sets `bytes_xfered`, optionally sends stop, and completes the request.

## Dependencies
The driver depends on MXS SSP register definitions and helpers, MXS DMAengine support, `stmp_reset_block()`, clocks, optional regulators, MMC slot GPIO helpers, and OF match data for `fsl,imx23-mmc` and `fsl,imx28-mmc`. It uses `mmc_of_parse()` for bus width and card properties and device-tree `broken-cd` for disabling hardware card detect.

## Integration Points
It integrates with the MMC core through `mxs_mmc_ops`, with the platform bus via `mxs_mmc_driver`, and with the SSP/DMA stack by filling `ssp->ssp_pio_words`, `ssp->dma_dir`, and `ssp->slave_dirn`. Card detect is provided by GPIO when available, otherwise by SSP status or polling; SDIO IRQs are toggled in SSP `CTRL0`/`CTRL1`. Suspend and resume only gate the SSP clock.

## Risks
The driver depends on DMA for command sequencing, not only for data, so DMA channel loss is fatal rather than a simple PIO fallback. IRQ handling records errors but request completion is driven by DMA callbacks, making ordering between controller IRQ and DMA completion important. The ADTC data-size adjustment collapses block count to one when scatterlist length differs from `blocks * blksz`, which is intentional but easy to misread. Clock timeout conversion warns if very small timeouts produce zero SSP ticks. Card-detect polarity and `broken-cd` handling can cause false presence results if firmware properties are wrong.

## Test and Build Signals
Build coverage should include `CONFIG_MMC_MXS`, MXS DMA, clock, regulator, and OF support. Probe should log `initialized` after `mmc_add_host()`. Runtime tests should cover command-only requests, read/write ADTC requests, CMD23 flows, stop commands after errors, SDIO IRQ enable/disable, broken-card-detect polling, suspend/resume clock gating, and DMA error paths reporting failed descriptor preparation or request DMA failure.
