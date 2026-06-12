# Research: sources/linux/drivers/mmc/host/mxcmmc.c

## Purpose
`mxcmmc.c` is the Freescale i.MX/MPC512x Multimedia Card Interface host driver for MX2/MX3-style SDHC hardware. It registers a platform MMC host named `mxc-mmc`, supports device tree matches for `fsl,imx21-mmc`, `fsl,imx31-mmc`, and `fsl,mpc5121-sdhc`, and bridges MMC core requests onto controller registers, optional DMA, PIO fallback, card-detect, power, clock, and SDIO interrupt handling.

## Important APIs and Data Structures
The central state is `struct mxcmci_host`, containing the `mmc_host`, MMIO base and physical address, clocks, current `mmc_request`/`mmc_command`/`mmc_data`, DMA channel/descriptor state, platform data, IRQ masks, command mode bits, work item, spinlock, watchdog timer, and `enum mxcmci_type` hardware variant. `mxcmci_ops` exposes `.request`, `.set_ios`, `.get_ro`, `.enable_sdio_irq`, and `.init_card` to the MMC core. Register access is wrapped by `mxcmci_readl/writel/readw/writew`, switching to big-endian access for MPC512x builds. Device tree match data selects the variant, while legacy `imxmmc_platform_data` supplies board callbacks and DMA request details.

## Control Flow
`mxcmci_probe()` allocates the host, parses firmware data, enables `ipg` and `per` clocks, resets the controller, validates the revision, configures transfer limits, requests optional DMA, installs the main IRQ, optionally calls platform init, sets up the watchdog, and calls `mmc_add_host()`. `mxcmci_request()` records the request, enables DMA when available, programs block count/size in `mxcmci_setup_data()`, and starts the command with response/data mode bits via `mxcmci_start_cmd()`. `mxcmci_irq()` acknowledges status, signals SDIO/card-detect events, completes commands on `STATUS_END_CMD_RESP`, and completes DMA writes on `STATUS_WRITE_OP_DONE`. PIO transfers run from `mxcmci_datawork()` and use `mxcmci_pull()`/`mxcmci_push()`, while DMA reads complete through `mxcmci_dma_callback()`. Data completion may issue a stop command before `mxcmci_finish_request()` calls `mmc_request_done()`.

## Dependencies
The driver depends on the MMC core, DMAengine, clocks, regulators, slot GPIO helpers, platform resources, optional legacy platform data, and i.MX DMA filtering. It also has PPC/MPC512x-specific endian and buffer swapping logic. Runtime behavior depends on controller status bits, two named clocks, optional `vmmc`, optional card-detect GPIO or DAT3 detect, and the DMA channel named `rx-tx` for device tree users.

## Integration Points
It integrates with the platform bus through `module_platform_driver(mxcmci_driver)`, with MMC through `mmc_host_ops`, with board files via `imxmmc_platform_data` callbacks (`setpower`, `get_ro`, `init`, `exit`), and with device tree through `mmc_of_parse()` and `mxcmci_of_match`. DMA integration is optional; failed setup falls back to PIO except for deferred probe. SDIO IRQ enablement is reflected in the interrupt mask, and card detect uses either controller insertion/removal bits or external callbacks/GPIOs.

## Risks
Concurrency is split across IRQ, workqueue, DMA callback, and watchdog paths, so request state must remain synchronized under `host->lock`. DMA is conditionally disabled for unaligned or short scatterlist entries, which can change transfer mode mid-request. MPC512x endian and buffer swapping make data correctness sensitive to build-time architecture configuration. The watchdog can force DMA error completion after a long timeout. Revision checking rejects unexpected hardware, and the code assumes specific clock names and register semantics.

## Test and Build Signals
Build coverage should include `CONFIG_MMC_MXC`, DMAengine, OF, and, if relevant, PPC/MPC512x endian paths. Probe logs include `i.MX/MPC512x SDHC driver`, revision mismatch errors, DMA fallback messages, and data error messages. Functional signals are successful `mmc_add_host()`, clock changes through `.set_ios`, read/write transfers through both DMA and PIO fallback, card insertion/removal detection, SDIO IRQ delivery, suspend/resume clock restoration, and absence of watchdog timeouts.
