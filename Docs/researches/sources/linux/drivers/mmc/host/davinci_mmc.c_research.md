# Research: sources/linux/drivers/mmc/host/davinci_mmc.c

## Purpose

Implements the legacy TI DaVinci MMC/SD/SDIO platform host driver. It programs DaVinci MMC registers, handles command/data requests from the MMC core, supports PIO and DMA transfers, manages SDIO interrupts, card-detect/write-protect callbacks, clock/power setup, CPU-frequency updates, and suspend/resume.

## Important APIs and Data Structures

- Register and bit macros define the DaVinci MMC, FIFO, interrupt, SDIO, clock, command, response, and timeout register ABI.
- `struct mmc_davinci_host` tracks the active command/data, `mmc_host`, clock, register mapping, IRQs, bus/data direction, DMA channels, PIO scatterlist iterator, controller version, timing conversion state, and optional CPU frequency notifier.
- `mmc_davinci_ops` implements MMC host operations: `.request`, `.set_ios`, `.get_cd`, `.get_ro`, and `.enable_sdio_irq`.
- `davinci_mmc_devtype[]` and `davinci_mmc_dt_ids[]` distinguish version 1 (`dm6441`) and version 2 (`da830`) controllers.
- Module parameters `rw_threshold`, `poll_threshold`, `poll_loopcount`, and `use_dma` tune FIFO/DMA behavior.

## Control Flow

Probe maps the MMIO resource, enables the clock, parses device tree or platform data, initializes controller registers, optionally acquires DMA channels, sets MMC limits/caps, registers a CPU-frequency notifier, calls `mmc_add_host()`, and requests main/SDIO IRQs.

Requests enter `mmc_davinci_request()`, which waits for the controller not to be busy, prepares data registers/FIFO/DMA state via `mmc_davinci_prepare_data()`, then issues the command through `mmc_davinci_start_command()`. PIO transfers move FIFO data in `davinci_fifo_data_trans()`, sometimes by polling `mmc_davinci_irq()` for small transfers. DMA uses separate TX/RX channels configured in `mmc_davinci_send_dma_request()`.

The main IRQ handler reads and accumulates status, services FIFO ready conditions, completes command responses, detects data done, maps timeout/CRC status to MMC errors, aborts/reset data paths on errors, and finishes requests through `mmc_davinci_cmd_done()` and `mmc_davinci_xfer_done()`. `set_ios` controls power callbacks, bus width, clock divider, and initialization clocks.

## Dependencies

The driver depends on platform devices/resources, `platform_data/mmc-davinci.h`, MMC core, slot GPIO helpers, clk APIs, DMAengine, scatterlist mapping iterators, CPU frequency notifiers, and Linux device property parsing.

## Integration Points

It registers as a `platform_driver` named `davinci_mmc`, binds to platform IDs and `ti,dm6441-mmc` / `ti,da830-mmc` compatibles, and exposes one `mmc_host` to the MMC core. Platform data may provide power, card-detect, write-protect, bus-width, max-frequency, and caps values. DMA bindings named `"tx"` and `"rx"` provide optional accelerated transfer paths.

## Risks

PIO and DMA share active request state, so error paths must stop scatterlist iterators and DMA channels exactly once. FIFO threshold assumptions require DMA segment lengths to align to `rw_threshold`; otherwise the driver falls back to PIO. Clock calculation and `ns_in_one_cycle` feed data timeout programming and are sensitive to input clock changes. This source snapshot contains duplicated lines and an apparent brace anomaly around platform-data parsing, which are build signals if compiling the snapshot directly.

## Test and Build Signals

Build with and without `CONFIG_CPU_FREQ`, with DMAengine enabled, and for both controller versions. Runtime signals include the probe message reporting DMA/PIO and bus width, successful `mmc_add_host()`, command/data completion, SDIO interrupt delivery, DMA fallback to PIO for unaligned transfers, and clean suspend/resume clock/reset behavior.
