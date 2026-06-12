# Research: sources/linux/drivers/mmc/host/sh_mmcif.c

## Purpose

This file implements the Renesas/SuperH MMCIF eMMC host driver. It is a standalone MMC host driver rather than an SDHCI wrapper. It provides asynchronous command/data/stop processing through a state machine split across request setup, hard IRQ, threaded IRQ, optional DMA completion, PIO buffer handlers, and timeout work.

## Important APIs and Data Structures

- `struct sh_mmcif_host` stores MMC host state, current request, platform device, clock, bus width, timing, error and power state, MMIO base, request state, wait target, delayed timeout work, scatterlist iterator, DMA channels, DMA completion, and DMA-active flag.
- `enum sh_mmcif_state` tracks idle, request, IOS, and timeout states.
- `enum sh_mmcif_wait_for` tracks the current asynchronous stage: command, single/multi read/write, read/write end, stop, or request idle.
- Command, interrupt, mask, status, and clock constants encode MMCIF register fields for response type, data direction, multi-block, auto CMD12, CRC/index checks, DDR, interrupt status, error classes, and timeout classes.
- MMC host ops are `sh_mmcif_request()`, `sh_mmcif_set_ios()`, and `mmc_gpio_get_cd`.
- DMA helpers request both TX and RX channels, configure slave addresses, start RX/TX transfers, and fall back to PIO if setup fails.

## Control Flow

Probe gets IRQs, maps MMIO, allocates an MMC host, parses OF MMC data, initializes host state, sets MMC capabilities and limits, gets/enables the clock, computes clock limits, enables runtime PM, resets hardware, masks interrupts, requests one or two threaded IRQs, initializes the thread mutex, adds the host, exposes PM QoS latency, then powers the clock down until needed.

`sh_mmcif_request()` rejects new work unless the state is idle, marks `STATE_REQUEST`, stores `host->mrq`, and calls `sh_mmcif_start_cmd()`. Command start programs block size for data requests, builds the command word in `sh_mmcif_set_cmd()`, clears interrupts, sets interrupt masks, writes the argument and command, sets `wait_for = MMCIF_WAIT_FOR_CMD`, and schedules timeout work.

The hard IRQ `sh_mmcif_intr()` reads and clears interrupt status, masks completed/cleaned interrupt sources, marks `sd_error` for error bits, and wakes the IRQ thread unless DMA is active. If DMA is active and an error occurs, it completes the DMA wait so the threaded path can abort.

The threaded IRQ `sh_mmcif_irqt()` cancels timeout work, serializes with `thread_lock`, dispatches by `wait_for`, and either continues waiting or finishes the current stage. `sh_mmcif_end_cmd()` reads command responses, starts DMA if channels are available, or starts PIO data handling. PIO read/write handlers move one block at a time through `sg_mapping_iter` and update interrupt masks for the next buffer or end event. Multi-block requests use hardware auto CMD12 and then `sh_mmcif_stop_cmd()` waits for the stop response. Final completion resets state to idle, clears `host->mrq`, and calls `mmc_request_done()`.

`sh_mmcif_set_ios()` handles power sequencing. Power-up enables the clock, runtime PM, sync reset, and DMA channel request. Power-off disables the MMCIF clock, releases DMA, drops runtime PM, disables the clock, and clears `power`. Power-on programs the requested bus clock. Timing and bus width are cached for command construction.

## Dependencies

The driver depends on Linux MMC core, MMC GPIO helpers, clocks, runtime PM, PM QoS, platform data `sh_mmcif`, platform devices, DMA engine including legacy SuperH DMA filtering, completions, delayed work, mutexes/spinlocks, and MMCIF register definitions from included platform headers. Device tree matching uses `renesas,sh-mmcif`.

## Integration Points

- Integrates with MMC core through `devm_mmc_alloc_host()`, `mmc_of_parse()`, `mmc_add_host()`, and `mmc_request_done()`.
- Integrates with regulators through `mmc_regulator_get_supply()` and `mmc_regulator_set_ocr()`.
- Supports both OF DMA channel names (`tx`, `rx`) and legacy SuperH platform DMA slave IDs.
- Uses optional second IRQ to separate error and normal interrupts.
- Uses platform data for OCR, extra capabilities, and special clock parent support.

## Risks

The driver has a complex asynchronous state machine, so races among hard IRQ, IRQ thread, DMA completion, timeout work, and remove are the main risk. The file itself notes a race concern around `mmc_remove_host()`, delayed work cancellation, and IRQ freeing. DMA fallback releases both channels and permanently switches to PIO for that host instance after failure. Error recovery may issue command-sequence break and a full sync reset, which can affect in-flight state. PIO paths assume block sizes divisible by 4 after register-derived adjustment. IOS changes are ignored when state is not idle, so callers rely on MMC core serialization.

## Test/Build Signals

Build requires MMC host support, platform device support, clocks, runtime PM, and optionally DMA engine/SuperH DMA. Runtime probe should log chip version and clock rate, with successful IRQ registration and host addition. Tests should cover command-only requests, single and multi-block reads/writes, automatic stop handling, PIO and DMA paths, DMA fallback, timeout work, CRC/timeout error IRQs, power cycle through `set_ios`, suspend interrupt masking, remove while idle, and card-detect GPIO behavior.
