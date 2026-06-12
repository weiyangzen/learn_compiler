# Research: sources/linux/drivers/mmc/host/usdhi6rol0.c

## Purpose

`usdhi6rol0.c` implements the Renesas USDHI6ROL0 SD/SDIO host controller driver. It provides a standalone MMC host with custom command/data state machine, PIO scatterlist page mapping and bounce buffering, optional DMAengine support with PIO fallback, card-detect and SDIO IRQ handling, clock/power/voltage/pinctrl control, request timeout recovery, and OF platform binding.

## Important APIs and Data Structures

- `struct usdhi6_host` stores MMC/MMIO/clock state, active request, PIO page mapping state, bounce buffer, current SG cursor, wait-state enum, interrupt masks/status, timeout work, DMA channels/active flag, and pinctrl states.
- `enum usdhi6_wait_for` models request progress: request idle, command, multi/single read/write, data end, stop, and DMA.
- `struct usdhi6_page` tracks a mapped page and virtual address for PIO.
- `usdhi6_ops` exposes `.request`, `.set_ios`, `.get_cd`, `.get_ro`, `.enable_sdio_irq`, `.start_signal_voltage_switch`, and `.card_busy`.
- Three IRQ handlers split responsibilities: `usdhi6_sd()` plus threaded `usdhi6_sd_bh()` for command/data, `usdhi6_sdio()` for SDIO IRQs, and optional `usdhi6_cd()` for card detect.

## Control Flow

Probe requires an OF node, gets named IRQs for data and SDIO plus optional card detect, allocates the MMC host, gets regulators and parses common MMC properties, gets pinctrl and optional UHS state, maps registers, enables the clock, validates the hardware version, masks interrupts, registers IRQs, initializes timeout work, requests DMA channels, sets MMC caps and limits, stores driver data, and registers the host.

`usdhi6_request()` cancels stale timeout work, stores the request, programs the timeout field, and calls `usdhi6_rq_start()`. Request start waits for command idle, validates multi-block block sizes, prepares SG state, programs block size/count, tries DMA for aligned transfers of at least 64 bytes, enables the controller DMA mode if DMA setup succeeded, enables response/error interrupts, schedules timeout work, writes stop mode, argument, and command.

The hard SD IRQ masks back to card-detect-only, acknowledges status, stores error/status bits, and wakes the threaded handler. The threaded state machine handles command responses, kicks DMA, performs PIO block reads/writes, advances SG/page state, sends/reads STOP where needed, sets bytes transferred, tracks APP_CMD, and completes through `usdhi6_request_done()`. PIO maps pages one at a time with `kmap()`, uses a bounce buffer for blocks crossing page boundaries, and unmaps/flushes as the SG advances. DMA completion unmaps DMA and then waits for controller buffer-ready/access-end status; DMA errors kill/release DMA and fall back to PIO behavior for later requests.

`set_ios()` handles reset/power for power-up/off, bus width and DDR mode for power-on, and clock divisor changes. Voltage switching updates `vqmmc` and selects default or UHS pinctrl state. Timeout work logs state, aborts DMA if active, assigns timeout errors based on the wait state, unmaps PIO pages, and completes the request.

## Dependencies

- Linux MMC, SD, SDIO, regulator, clock, DMAengine, DMA mapping, highmem, pinctrl, platform, OF, scatterlist, delayed work, and interrupt APIs.
- Named platform IRQs: `data`, `SDIO`, and optionally `card detect`.
- Device tree compatible `renesas,usdhi6rol0`.

## Integration Points

- Common MMC properties and regulators are parsed with `mmc_of_parse()` and `mmc_regulator_get_supply()`.
- SDIO IRQs are exposed through `mmc_signal_sdio_irq()`.
- Card detection uses a dedicated IRQ when present, otherwise sets `MMC_CAP_NEEDS_POLL`.
- DMA uses separate `tx` and `rx` DMAengine channels configured against `USDHI6_SD_BUF0`.
- Signal voltage switching combines generic `mmc_regulator_set_vqmmc()` with pinctrl state switching.

## Risks

- The custom state machine has many wait states and completion exits; timeout, IRQ, stop, DMA, and PIO paths all mutate `host->wait` and `host->mrq`.
- PIO page mapping uses `kmap()` and manual cross-page bounce logic; all error paths must unmap `pg` and `head_pg`.
- DMA setup failure releases both DMA channels, disabling DMA permanently for the device after a runtime DMA failure.
- Multi-block and SDIO extended block-size constraints are enforced in software and can reject unusual but otherwise legal request shapes.
- Fixed 4-second request timeout is advertised as `max_busy_timeout` and does not honor every command's individual busy timeout.

## Test and Build Signals

- Build requires platform OF support, DMAengine, pinctrl, regulator, and MMC/SDIO APIs.
- Runtime logs include hardware version mismatch, timeout state dumps, INFO2 error bits, DMA fallback warnings, SG alignment warnings, and page-unmap warnings.
- Tests should cover card-detect IRQ and polling fallback, SDIO IRQs, regulator/pinctrl voltage switching, 1-bit/4-bit and DDR mode, command-only requests, single and multi-block PIO read/write, cross-page bounce-buffer transfers, DMA read/write, DMA failure fallback, STOP handling, APP_CMD tracking, timeout work, and remove cleanup.

