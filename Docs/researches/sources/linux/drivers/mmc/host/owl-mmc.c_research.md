# Research: sources/linux/drivers/mmc/host/owl-mmc.c

## Purpose
`owl-mmc.c` is the Actions Semi Owl SoCs SD/MMC host driver. It provides a platform MMC host for `actions,owl-mmc`, programs Owl SDC registers, uses an external DMA channel for data transfers, supports SD/MMC high-speed, 4-bit data, DDR50 timing, basic voltage switching, and GPIO-based card-detect/write-protect callbacks.

## Important APIs and Data Structures
`struct owl_mmc_host` contains device/reset/clock/MMIO resources, command and DMA completions, spinlock, IRQ, current clock and DDR state, DMA direction/channel/descriptor/config, and current MMC request objects. `owl_mmc_ops` exposes `.request`, `.set_ios`, `.get_ro`, `.get_cd`, and `.start_signal_voltage_switch`. Register helper `owl_mmc_update_reg()` toggles individual bits. Command setup is handled by `owl_mmc_send_cmd()`, while data DMA setup is in `owl_mmc_prepare_data()`.

## Control Flow
`owl_mmc_probe()` allocates the MMC host, maps registers, gets the clock and reset control, sets core limits/capabilities/OCR, parses firmware properties, configures the DMA mask, requests the `mmc` DMA channel, initializes DMA register addresses, requests the IRQ, and adds the host. `owl_mmc_request()` optionally maps and submits a DMA descriptor, sends the command, waits synchronously for SDC completion, waits for DMA completion, sends a stop command if needed, sets `bytes_xfered`, and completes the request. `owl_irq_handler()` acknowledges transfer-end status and completes `sdc_complete`; the DMA callback completes `dma_complete`.

## Dependencies
The driver depends on platform resources, reset controller, clock framework, DMAengine, MMC core, slot GPIO helpers, and OF match data. Data transfers require a DMA channel named `mmc`; there is no PIO data path. The controller is programmed through Owl-specific `SD_EN`, `SD_CTL`, `SD_STATE`, command/argument/response, and data/block registers.

## Integration Points
MMC integration is direct via `owl_mmc_ops`. Firmware integration comes from `mmc_of_parse()` and the `actions,owl-mmc` compatible. Card-detect and write-protect use generic MMC GPIO helpers. Voltage switching is implemented by toggling `OWL_SD_EN_S18EN`; DDR50 mode toggles `OWL_SD_EN_DDREN` and changes read/write delay programming.

## Risks
The request path waits synchronously for completions and can block up to seconds on command or DMA timeouts. Data transfer support is DMA-only, so DMA mapping or descriptor failure ends the request with an error. `owl_mmc_prepare_data()` does not check the return value of `dma_map_sg()` before descriptor preparation. Error handling in `owl_mmc_send_cmd()` contains a duplicated `return`, and response packing for short responses is hardware-specific. SDIO is explicitly unsupported through `MMC_CAP2_NO_SDIO`.

## Test and Build Signals
Build coverage should include `CONFIG_MMC_OWL`, DMAengine, reset, clock, and OF support. Probe should acquire the reset, clock, IRQ, and `mmc` DMA channel and log the DMA channel name. Runtime tests should cover command-only requests, read/write DMA transfers, timeout/error handling, stop commands, 1-bit/4-bit bus width changes, DDR50 clock delay selection, 1.8 V/3.3 V voltage switch, card-detect/write-protect GPIOs, and clean channel release on remove.
