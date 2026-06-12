# Research: sources/linux/drivers/mmc/host/mvsdio.c

## Purpose

This file implements the Marvell Orion MMC/SD/SDIO host controller driver. It handles command setup, DMA or PIO data transfers, AutoCMD12 stop handling, SDIO card interrupts, controller power/clock programming, MBUS window setup, timeout recovery, and platform-driver registration.

## Important APIs/Data Structures

- `struct mvsd_host` stores the MMIO base, current request, lock, transfer mode, interrupt enable mask, host-control register cache, PIO buffer state, mapped SG fragment count, timing data, timer, MMC host, device, and clock.
- `mvsd_ops` exposes `.request`, `.get_ro`, `.set_ios`, and `.enable_sdio_irq` to the MMC core.
- `maxfreq` and `nodma` module parameters cap the card clock and force PIO transfers respectively.
- Inline macros `mvsd_write()` and `mvsd_read()` access register offsets from `mvsdio.h`.
- `mvsd_timeout_timer()` is the software timeout fallback when the controller fails to raise an expected interrupt.

## Control Flow

- Probe requires DT, gets IRQ and clock, allocates the MMC host, sets OCR and transfer limits, parses MMC DT properties, maps registers, optionally configures MBUS remapping windows, powers the controller down, requests IRQ, initializes the timeout timer, and registers the host.
- `mvsd_request()` builds the command register from opcode and response flags, configures data transfer mode and interrupt expectations when `mrq->data` exists, optionally programs AutoCMD12, writes arguments, clears status, starts the command, enables normal/error interrupts, and arms a timeout timer.
- `mvsd_setup_data()` waits for a hardware FIFO-empty quirk, computes the data timeout index, programs block size/count and host timeout bits, then selects PIO when forced or alignment is unsuitable, otherwise maps one SG list for DMA and writes the physical address registers.
- `mvsd_irq()` first ignores late spurious interrupts after all interrupts are disabled, then handles PIO RX/TX FIFO service if a PIO transfer is active. For completion events, it disables request interrupts, deletes the timer, finishes command and data status, handles AutoCMD12 response/errors, and calls `mmc_request_done()`.
- `mvsd_finish_cmd()` reconstructs 136-bit or 48-bit responses from the controller's packed response registers and maps command error bits to MMC errors.
- `mvsd_finish_data()` clears PIO state or unmaps DMA, maps data error bits, computes transferred bytes from remaining block count, and fills stop-command response/error state for AutoCMD12.
- `mvsd_timeout_timer()` resets the controller, disables interrupts, marks command/data timeout errors, finishes cleanup, and completes the request when hardware interrupts do not arrive.
- `mvsd_set_ios()` handles power-up/down, clock divider programming, bus mode, timeout enable, push-pull/open-drain, and 4-bit width.

## Dependencies

- Depends on `mvsdio.h` for the register map and bit definitions.
- Uses platform-device and DT APIs, MMC core, GPIO write-protect helper, clocks, MMIO, interrupts, timers, DMA mapping, scatterlists, unaligned access helpers, and Marvell MBUS APIs.
- DMA is direct address programming through controller registers rather than DMAengine.

## Integration Points

- The MMC core sends requests through `mvsd_request()` and controls power/clock/bus settings through `mvsd_set_ios()`.
- SDIO IRQs are controlled by `mvsd_enable_sdio_irq()` and signaled through `mmc_signal_sdio_irq()` when `MVSD_NOR_CARD_INT` arrives.
- Marvell MBUS integration via `mv_mbus_dram_info()` and `mv_conf_mbus_windows()` configures memory windows needed for DMA access on Orion-style SoCs.
- DT compatible `marvell,orion-sdio` selects this platform driver.

## Risks

- The driver advertises `mmc->max_segs = 1`; multi-SG requests are not supported by the direct DMA path and must be constrained by the core.
- DMA has strict alignment requirements, including a 64-byte alignment concern for host-to-card writes. Incorrect fallback logic can corrupt writes.
- PIO handling contains hardware-specific workarounds for unreliable RX/TX FIFO status bits and unaligned tail bytes.
- Timeout recovery resets hardware while completing outstanding requests; races with IRQ completion must be protected by `host->lock`.
- The clock setup computes `mmc->f_min` before `host->base_clock` is assigned in probe, which is suspicious and should be treated carefully if modifying frequency code.

## Test/Build Signals

- Build coverage requires the Marvell SDIO platform driver and `mvsdio.h`.
- Probe success depends on DT node, IRQ, clock, MMIO resource, optional MBUS information, and successful `mmc_add_host()`.
- Runtime validation should include command-only requests, DMA read/write with aligned buffers, PIO fallback for unaligned/forced transfers, AutoCMD12 multi-block transfers, SDIO IRQ signaling, card clock changes, power cycles, and timeout recovery.
- Module-parameter tests should cover `maxfreq` limiting and `nodma=1` forcing PIO.
