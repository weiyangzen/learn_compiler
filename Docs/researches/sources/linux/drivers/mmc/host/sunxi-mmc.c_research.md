# Research: sources/linux/drivers/mmc/host/sunxi-mmc.c

## Purpose

`sunxi-mmc.c` is the Allwinner sunxi SD/MMC/eMMC host controller driver. It implements command issuance, IDMAC descriptor setup, interrupt-driven completion, clock phase and timing control, regulator power handling, SDIO IRQ delivery, voltage switching, hardware reset, runtime PM, and SoC-specific capability selection for multiple Allwinner controller generations.

## Important APIs and Data Structures

- `struct sunxi_mmc_host` stores device/MMC pointers, MMIO base, reset and clock handles, IRQ state, active request, manual-stop request, DMA descriptor memory, voltage regulator state, and timing-mode selection.
- `struct sunxi_mmc_cfg` describes per-compatible capabilities: IDMAC descriptor size/shift, phase delay table, calibration support, DATA0 masking, new timing requirements, and CCU timing-mode switching.
- `struct sunxi_idma_des` is the hardware IDMAC descriptor format.
- `sunxi_mmc_ops` exposes `.request`, `.set_ios`, GPIO `.get_ro`/`.get_cd`, `.enable_sdio_irq`, `.start_signal_voltage_switch`, `.card_hw_reset`, and `.card_busy`.
- `sunxi_mmc_of_match` maps many `allwinner,*-mmc` and `*-emmc` compatibles to configuration structures.

## Control Flow

Probe allocates the host, reads resources and per-SoC configuration, enables/reset clocks, requests the threaded IRQ, allocates one coherent page for IDMAC descriptors, decides whether new timing mode is active, configures MMC caps and size limits, parses OF properties, initializes the controller, enables autosuspend runtime PM, and registers the MMC host.

`sunxi_mmc_request()` validates any pending `set_ios()` error, maps data for DMA when present, encodes the command and interrupt mask from MMC response/data flags, starts IDMAC for data transfers, stores `host->mrq`, writes argument and command registers, and then relies on interrupts. The top-half IRQ accumulates masked controller interrupt bits and IDMAC status under a spinlock. It waits for command completion after response timeouts and waits for receive DMA completion where needed. `sunxi_mmc_finalize_request()` decodes errors, reads responses, sets transferred bytes, resets DMA/FIFO state, unmaps SGs, clears status, and either completes immediately or wakes the threaded handler for a manual stop command after data errors.

Clock changes stop the output clock, optionally switch CCU timing mode, set module clock rate, program internal divider/new timing bits, apply sample/output phase delays, run delay calibration, and restart the output clock. `set_ios()` also handles regulators and bus width. Runtime suspend disables the IRQ before clocks go off to avoid false interrupts; runtime resume re-enables clocks, reinitializes hardware, restores bus width/clock, and enables the IRQ.

## Dependencies

- Linux MMC, SD, SDIO, GPIO CD/WP, regulator, platform, OF, PM runtime, reset, clock, DMA mapping, scatterlist, spinlock, and interrupt APIs.
- Allwinner CCU helper functions `sunxi_ccu_set_mmc_timing_mode()` and `sunxi_ccu_get_mmc_timing_mode()` for controllers with switchable timing mode.
- Hardware register and IDMAC descriptor definitions embedded in this file.

## Integration Points

- Common MMC DT properties are parsed by `mmc_of_parse()`, while compatible data controls low-level timing and DMA descriptor behavior.
- GPIO write-protect/card-detect are delegated to generic MMC GPIO helpers.
- Regulators `vmmc` and `vqmmc` are used for card power and voltage switching.
- SDIO IRQs keep the runtime-PM device active while enabled and call `mmc_signal_sdio_irq()`.
- System sleep uses `pm_runtime_force_suspend()` and `pm_runtime_force_resume()`.

## Risks

- DMA requires 4-byte-aligned scatterlist offsets and lengths; `sunxi_mmc_map_dma()` returns `-EINVAL` after mapping without unmapping on the unaligned path, so error handling changes should inspect map/unmap symmetry carefully.
- Data errors are converted broadly to `-ETIMEDOUT`, losing some hardware error specificity.
- Manual stop recovery is separated into the threaded IRQ path and depends on `host->manual_stop_mrq` lifetime.
- Timing support differs substantially by SoC; enabling DDR/UHS/HS200 without delay chains or new timing mode is explicitly masked out.
- Runtime suspend disables IRQs before reset/clock off; ordering mistakes can produce stalled systems from fake interrupts.

## Test and Build Signals

- Build requires Allwinner clock support when CCU timing-mode helpers are enabled and the relevant OF compatibles.
- Runtime signals include reset timeout errors, clock update timeouts, DMA map/alignment errors, manual stop failures, timing-mode warnings, and initialization messages reporting maximum request size and new-timing mode.
- Test coverage should include old and new timing SoCs, 1/4/8-bit widths, SDIO IRQ enable/disable, regulator voltage switching, card hardware reset, receive and transmit DMA, multi-block auto-stop, error-triggered manual stop, runtime suspend/resume, and unaligned SG rejection.

