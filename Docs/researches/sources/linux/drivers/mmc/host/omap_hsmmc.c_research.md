# Research: sources/linux/drivers/mmc/host/omap_hsmmc.c

## Purpose
`omap_hsmmc.c` drives the OMAP high-speed MMC/SD/SDIO controller used by OMAP2/3/4 and AM33xx-family systems. It handles SDHCI-like register programming, command/data IRQs, DMAengine transfers with pre/post request mapping, voltage and PBias regulators, SDIO wake IRQs, runtime PM context save/restore, high-speed/DDR bus modes, and device-tree/platform-data compatibility.

## Important APIs and Data Structures
`struct omap_hsmmc_host` stores MMIO base, clocks, regulators, current request/command/data, IRQ and wake IRQ state, DMA channels and cookies, saved register context, platform data, capability flags such as `AUTO_CMD23`, and SDIO IRQ state. `omap_hsmmc_ops` provides `.pre_req`, `.post_req`, `.request`, `.set_ios`, `.get_cd`, `.get_ro`, and `.enable_sdio_irq`. OF match data supplies register offsets and controller quirks such as broken multiblock reads or missing wakeup support.

## Control Flow
`omap_hsmmc_probe()` derives platform data from OF when available, maps resources, allocates an MMC host, enables runtime PM, obtains clocks, configures capabilities and bus power, requests RX/TX DMA channels, requests the IRQ, obtains regulators, configures optional wake IRQ support, registers the host, and installs debugfs. `omap_hsmmc_request()` prepares DMA/data timeout state, handles SBC/CMD23 sequencing, starts pending DMA, and writes the command register. `omap_hsmmc_irq()` reads and clears status, reports SDIO IRQs, maps command/data errors, resets controller FSMs on incomplete commands, and calls command/data completion helpers. DMA completion unmaps scatterlists and coordinates with request completion through `host->dma_ch`.

## Dependencies
The driver depends on MMC core, DMAengine, clocks (`fck`, optional debounce clock), runtime PM, pinctrl, wake IRQ helpers, regulators (`vmmc`, `vqmmc`/`vmmc_aux`, optional `pbias`), slot GPIO helpers, platform data in `hsmmc-omap.h`, and OF data. It also relies on controller-specific register bits for bus power, voltage select, command/data reset, SDIO IRQ, and auto CMD23.

## Integration Points
MMC integration is through `omap_hsmmc_ops`, including asynchronous DMA mapping via `.pre_req`/`.post_req`. Device tree integration recognizes `ti,omap2-hsmmc`, `ti,omap3-hsmmc`, `ti,omap4-hsmmc`, `ti,am33xx-hsmmc`, and related compatibles. Runtime PM saves/restores controller context and pinctrl state. SDIO IRQ support is enabled only when wake IRQ configuration succeeds. Debugfs exposes register snapshots under the MMC host debugfs root when enabled.

## Risks
Request completion is sensitive to races among command IRQ, transfer IRQ, and DMA callback; `irq_lock`, `req_in_progress`, and `dma_ch` protect this but make changes risky. Runtime suspend must avoid losing pending SDIO IRQs on DAT1. Regulator and PBias sequencing differs for removable and non-removable cards. Some hardware has multiblock read errata, updated reset behavior, or missing wakeup support. The driver mutates `omap_hsmmc_ops.multi_io_quirk` for broken controllers, which is global driver state.

## Test and Build Signals
Build coverage should include `CONFIG_MMC_OMAP_HS`, OF, DMAengine, regulators, pinctrl, runtime PM, debugfs, and wake IRQ support. Probe logs should identify DMA channel failures, regulator/PBias errors, wake IRQ setup results, and multiblock-read errata messages. Runtime validation should cover card detect/write protect GPIOs, 1/4/8-bit bus modes, high-speed and DDR timing, CMD23 and manual SBC paths, DMA pre/post mapping, busy responses, SDIO IRQ wake from runtime suspend, system suspend/resume, and debugfs register reads.
