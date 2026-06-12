# Research: sources/linux/drivers/mmc/host/jz4740_mmc.c

## Purpose
This file implements the Ingenic JZ47xx/X1000 SD/MMC platform host driver. It programs the JZ MMC registers, handles command/response/data completion, supports PIO and external DMA transfer modes, manages regulators and clocks, and exposes a standard `mmc_host_ops` interface to the MMC core.

## Important APIs/Data Structures
- `enum jz4740_mmc_version` selects register behavior and SoC quirks for JZ4740, JZ4725B, JZ4760, JZ4780, and X1000.
- `enum jz4740_mmc_state` tracks threaded request progress through response read, data transfer, stop command, and done.
- `enum jz4780_cookie` records DMA mapping ownership across `pre_req`, in-request mapping, and `post_req`.
- `struct jz4740_mmc_host` stores the MMC host, platform device, clock, IRQ, MMIO base/resource, active request/command, IRQ mask, timer, SG iterator, state, DMA channels, and mode flags.
- `jz4740_mmc_ops` provides `request`, `pre_req`, `post_req`, `set_ios`, GPIO card-detect/write-protect, SDIO IRQ, and voltage-switch hooks.

## Control Flow
Probe allocates an MMC host, parses DT properties, gets supplies, IRQ, clock, and MMIO resource, resets the controller, requests a threaded IRQ, initializes the timeout timer, optionally acquires DMA channels, and registers the host. A request stores `host->req`, clears pending IRQs, enables command-complete IRQ, arms a 5-second timer, and sends the command. The hard IRQ filters and acknowledges status, converts response/data errors, disables the awakened IRQ source, and wakes the thread. The threaded IRQ reads responses, performs DMA or PIO data transfer, checks transfer status, optionally sends a stop command, unmaps DMA if needed, and calls `mmc_request_done()`. IOS changes control clock rate, reset/power sequencing, regulators, and bus width.

## Dependencies
- Linux MMC host/core, slot GPIO, regulator, clock, DMA engine, scatterlist, IRQ, timer, pinctrl, platform, and OF property APIs.
- Architecture cache flushing support is included for SG/PIO interactions.
- DMA support depends on named channels `"tx-rx"` or separate `"tx"`/`"rx"` channels and adapts `mmc->max_seg_size` to DMA engine limits.

## Integration Points
- MMC core enters through `mmc_host_ops`; card detect and write protect are delegated to MMC GPIO helpers.
- `pre_req`/`post_req` integrate with MMC core request pre-mapping to reduce latency when DMA is available.
- The driver supports SDIO interrupts by masking/unmasking `JZ_MMC_IRQ_SDIO` and calling `mmc_signal_sdio_irq()`.
- OF match data selects SoC version and therefore register width, DMA bit placement, low-power clock mode, and maximum clock limits.

## Risks
- PIO paths rely on polling FIFO IRQ bits and a timer fallback; missed IRQs or long polling can leave the request waiting until the fixed 5-second timeout.
- DMA cookie handling must stay consistent across pre-mapped and in-flight mappings to avoid leaks or double unmaps.
- JZ4760 is explicitly capped at 24 MHz because 50 MHz is unreliable with many cards.
- The fixed busy timeout is a known limitation; the code does not fully honor per-command `busy_timeout`.
- Power and clock transitions are split across MMC power modes, so regulator failures can leave partially enabled state if not handled carefully.

## Test/Build Signals
- Build coverage requires the platform driver, MMC core, DMA engine, regulator, GPIO CD/WP, and pinctrl APIs.
- Runtime logs report whether the host uses DMA or PIO and the detected bus width.
- Error paths are observable through response timeout/CRC bits, data timeout/CRC bits, DMA descriptor allocation failures, and timeout timer expiry.
