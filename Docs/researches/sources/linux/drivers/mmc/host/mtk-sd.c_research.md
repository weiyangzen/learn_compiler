# Research: sources/linux/drivers/mmc/host/mtk-sd.c

## Purpose

This file implements the MediaTek MSDC SD/MMC/eMMC host controller driver. It supports many SoC variants, descriptor-based DMA, SD/SDIO/eMMC operation, HS200/HS400 tuning, CQHCI command queueing, host software queue fallback, SDIO IRQ wake handling, runtime PM, and extensive controller patch-bit initialization.

## Important APIs/Data Structures

- Register offsets and masks define the MSDC core, SDC command/status, DMA engine, tuning registers, eMMC 5.0/5.1 registers, top-pad registers, and CQHCI window.
- `struct mtk_mmc_compatible` captures SoC-specific behavior: divider width, top-base requirement, async FIFO, data tuning, busy check, stop-clock fixes, 64-bit DMA support, internal card detect, new TX/RX paths, and SPM resource release.
- `struct msdc_host` is the main runtime state: device, current request/command/data, MMIO bases, DMA descriptors, clocks, pinctrl states, timeout work, reset, regulator state, timing/tuning fields, CQHCI/HSQ state, and saved PM registers.
- `struct mt_gpdma_desc` and `struct mt_bdma_desc` are hardware DMA descriptors; `struct msdc_dma` holds coherent GPD/BD pools.
- `mt_msdc_ops` exposes MMC callbacks for request/pre/post, I/O settings, card detect, SDIO IRQ, voltage switching, busy polling, tuning, HS400 preparation/execution, enhanced strobe, and eMMC hardware reset.
- `msdc_cmdq_ops` integrates the controller with CQHCI enable/disable lifecycle.

## Control Flow

- Probe validates DT, allocates `mmc_host`, parses MMC properties, maps base and optional top registers, gets regulators, clocks, reset, IRQ, and pinctrl states, parses MediaTek tuning properties, configures caps and transfer limits, allocates coherent DMA descriptors, ungates clocks, initializes hardware, optionally initializes CQHCI or HSQ, requests the IRQ, enables runtime PM, and registers the host.
- Request handling starts in `msdc_ops_request()`. Data is DMA-mapped through `msdc_prepare_data()`, then either an SBC or main command is issued through `msdc_start_command()`.
- `msdc_start_command()` checks command/data bus readiness, resets non-empty FIFOs, builds a raw command word with response type, data type, stop/voltage-switch bits, block length, direction, and AutoCMD23 when applicable, enables command interrupts, and writes `SDC_ARG`/`SDC_CMD`.
- Command IRQ completion in `msdc_cmd_done()` reads responses, handles CRC/timeout errors, optional AutoCMD status, disables command interrupts, and advances to the next command, data start, or request completion through `msdc_cmd_next()`.
- `msdc_start_data()` sets up DMA descriptors with `msdc_dma_setup()`, enables data interrupts, and starts the DMA engine. `msdc_data_xfer_done()` stops DMA, waits for idle, handles completion or errors, resets hardware on failures, records bytes transferred, and either sends stop or completes the request.
- `msdc_irq()` loops over pending masked interrupts, disables SDIO IRQs before signaling, handles card-detect interrupts, dispatches CQHCI command-queue IRQs, and routes normal events to command or data completion.
- Clock and I/O changes flow through `msdc_ops_set_ios()`, `msdc_set_buswidth()`, and `msdc_set_mclk()`, including regulator transitions, timing mode changes, divider programming, tune-parameter restore, and new TX path setup.
- Tuning scans delay phases through `msdc_tune_response()`, `msdc_tune_data()`, `msdc_tune_together()`, and HS400-specific tuning helpers, then stores successful tune registers for later clock changes and PM restore.
- Runtime PM saves/restores many controller and top-pad registers, handles SDIO wake pinctrl/IRQ transitions, gates/ungates clocks, and resumes HSQ if enabled.

## Dependencies

- Kernel subsystems: platform driver, Device Tree, MMC core, CQHCI, MMC host software queue, DMA coherent allocation and mapping, clocks, resets, regulators, pinctrl, GPIO card-detect helpers, IRQs, runtime/system PM, wake IRQs, workqueues, and I/O polling.
- Local headers `cqhci.h` and `mmc_hsq.h` provide command queue and software queue integration.
- DT properties include generic MMC properties plus MediaTek-specific tuning values such as `mediatek,latch-ck`, `hs400-ds-delay`, `mediatek,hs400-ds-dly3`, command internal delays, tuning step, `supports-cqe`, and optional `sdio_wakeup` IRQ/pinctrl state.

## Integration Points

- MMC core request and tuning paths call `mt_msdc_ops`; CQHCI uses `msdc_cmdq_ops` when `supports-cqe` is present.
- SoC compatibility data is selected from `msdc_of_ids` and drives most register-layout and tuning decisions.
- DMA descriptors are programmed directly into the controller DMA engine rather than using DMAengine channels.
- SDIO IRQ support integrates with MMC async IRQ, wake IRQ registration, pinctrl state switching, and runtime PM reference management.
- Runtime PM interacts with the MMC core and CQHCI suspend/resume through `pm_runtime_force_suspend()` and `cqhci_suspend()`.

## Risks

- The driver multiplexes many SoC quirks through `mtk_mmc_compatible`; missing a flag for a new compatible can produce subtle timing, FIFO, or DMA failures.
- Descriptor DMA requires correct checksums, EOL flags, 64-bit high-address fields, and SG count limits. Any descriptor layout mistake can hang DMA or corrupt data.
- Request completion is split across command IRQs, data IRQs, timeout work, CQHCI, and HSQ. Incorrect state clearing of `host->cmd`, `host->data`, or `host->mrq` can double-complete or lose requests.
- Tuning algorithms depend on phase maps and repeated `mmc_send_tuning()` calls; unstable windows can pass once and fail later if saved/restore logic is wrong.
- Runtime PM saves a large register set and conditionally switches SDIO wake pinctrl; missing one register can break resume only in high-speed or CQE modes.

## Test/Build Signals

- Build coverage requires MediaTek MMC support plus CQHCI and HSQ headers when those features are enabled.
- Probe logs and successful host registration validate resources: base/top MMIO, clocks, reset, pinctrl states, DMA descriptor allocation, IRQ, and optional CQHCI/HSQ setup.
- Functional tests should cover SD, SDIO, and eMMC modes; multi-SG DMA reads/writes; AutoCMD23; card detect; SDIO IRQ and wake; voltage switching; HS200/HS400 tuning; enhanced strobe; CQE enable/disable; and runtime suspend/resume.
- Error signals include command timeout/CRC, data timeout/CRC, DMA descriptor checksum/protect errors, request timeout work firing, and hardware reset paths.
