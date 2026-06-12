# Research: sources/linux/drivers/mmc/host/tmio_mmc_core.c

## Purpose

`tmio_mmc_core.c` implements the shared MMC/SD/SDIO core for Toshiba Mobile IO and related controller IPs used by multiple SoCs. It supplies MMC host operations, command/data sequencing, PIO transfers, optional platform DMA integration, IRQ dispatch, SDIO IRQ handling, request timeout/reset recovery, power and clock transitions through glue callbacks, host allocation/probe/remove helpers, and runtime PM helpers.

## Important APIs and Data Structures

- `tmio_mmc_ops` exposes `.request`, `.set_ios`, `.get_ro`, `.get_cd`, `.enable_sdio_irq`, and `.multi_io_quirk`.
- `tmio_mmc_host_alloc()`, `tmio_mmc_host_probe()`, and `tmio_mmc_host_remove()` are exported for platform drivers.
- `tmio_mmc_irq()`, `tmio_mmc_enable_mmc_irqs()`, `tmio_mmc_disable_mmc_irqs()`, and `tmio_mmc_do_data_irq()` are exported IRQ/data helpers.
- `tmio_mmc_host_runtime_suspend()` and `tmio_mmc_host_runtime_resume()` are exported PM helpers.
- The shared `struct tmio_mmc_host` and `struct tmio_mmc_dma_ops` contracts are defined in `tmio_mmc.h`.

## Control Flow

Platform glue calls `tmio_mmc_host_alloc()` to map registers, allocate `mmc_host`, initialize core ops, parse common MMC OF properties, and store driver data. `tmio_mmc_host_probe()` validates clocks, initializes OCR/regulators, requests optional CD/WP GPIOs, sets MMC caps and limits, configures native hotplug and SDIO masks, stops the clock, resets hardware, initializes locks/work, requests DMA through glue-provided ops, enables runtime PM, and registers the host.

Requests start in `tmio_mmc_request()`, which stores the active request under `host->lock` and calls `tmio_process_mrq()`. SET_BLOCK_COUNT (`mrq->sbc`) is handled as a first command before the main command. Data setup validates small block sizes in wide bus modes, initializes the scatterlist cursor, programs transfer length/block count, and asks the DMA backend to start. Commands are encoded from MMC response/data flags, argument is written, command interrupts are enabled, and a delayed reset work item is scheduled.

IRQ handling reads merged status, clears interrupt status, then dispatches card-detect, command, PIO data-ready, data-end, platform DMA IRQ, and SDIO IRQ events. Command IRQs read/reorder responses, map timeout/CRC/index errors, and either enable PIO data interrupts, queue DMA issue work, or schedule completion. Data-end paths update bytes transferred, handle auto-CMD12 response, copy DMA bounce-buffer reads, and schedule done work. Completion cancels timeout work, ends/aborts DMA as needed, calls optional retune/fixup hooks, continues after SET_BLOCK_COUNT when required, and calls `mmc_request_done()`.

`set_ios()` serializes with a mutex and temporarily marks `host->mrq` busy to block request processing while power, clock, width, and busy-timeout state are updated. Runtime PM disables IRQs, stops the clock, calls glue clock-disable, and restores/reset/enables DMA on resume.

## Dependencies

- `tmio_mmc.h` register definitions and host/DMA contracts.
- Linux MMC core, card helpers, GPIO CD/WP, regulators, DMA mapping, highmem, workqueues, PM runtime/QoS, OF parsing, platform devices, scatterlists, and interrupt APIs.
- Platform data flags from `linux/platform_data/tmio.h` select SDIO IRQs, data-port width, idle-wait behavior, CMD12 control, busy timeout, and SoC variants.

## Integration Points

- Glue drivers provide clock callbacks, optional reset/request fixup/retune/multi-IO/SDIO hooks, DMA ops, bus shift, IRQ registration, and platform capabilities.
- Native hotplug uses TMIO card insert/remove IRQs when no GPIO/polling/removable constraints override it.
- SDIO IRQ enable holds a runtime-PM reference while card IRQs are enabled.
- Regulator supplies are used through generic MMC helpers; fallback OCR comes from `tmio_mmc_data`.
- PM QoS exposes a latency limit after successful host registration.

## Risks

- Request, timeout, IRQ, done-work, and `set_ios()` paths coordinate through `host->mrq`, including `ERR_PTR()` sentinel values; races here can lead to dropped or double-completed requests.
- Data transfer code supports 16/32/64-bit ports and odd byte counts, with an explicit little-endian FIXME in the 16-bit path.
- Auto-CMD12 is assumed for most stop handling and logs unsupported stop commands rather than issuing arbitrary stop requests.
- Delayed reset work resets hardware after missing interrupts and then completes the request; changes must avoid racing normal completion.
- DMA backends are platform-defined and may complete from workqueue or IRQ contexts, so `tmio_mmc_do_data_irq()` must remain callable with `host->lock` held.

## Test and Build Signals

- Build requires at least one TMIO-family glue driver and `CONFIG_MMC`.
- Runtime logs include missing interrupt timeout warnings, spurious command/data IRQ warnings, unsupported stop messages, regulator debug failures, and concurrent `set_ios()` diagnostics.
- Tests should cover command-only requests, SET_BLOCK_COUNT followed by data, single/multi-block PIO read/write, DMA read/write and DMA abort, card detect via GPIO and native IRQ, SDIO IRQ enable/disable, runtime suspend/resume, regulator power cycling, timeout recovery, and platform data-port width variants.

