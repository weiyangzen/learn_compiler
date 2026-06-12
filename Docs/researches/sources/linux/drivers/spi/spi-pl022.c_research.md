# Research: sources/linux/drivers/spi/spi-pl022.c

## Purpose

This file implements the AMBA PrimeCell PL022/PL023 SSP controller as a Linux SPI controller. It supports several hardware variants through AMBA ID matched `vendor_data`, exposes ordinary SPI transfers through `spi_controller`, and can run transfers in polling, interrupt, or DMA mode depending on per-device PL022 controller data.

## Important APIs/data structures

- `struct vendor_data` describes FIFO depth, maximum bits-per-word, extended control register support, loopback capability, and internal chip-select support for each AMBA variant.
- `struct pl022` is the controller-private runtime state: AMBA device, mapped registers, clock, SPI controller, current transfer buffers, FIFO accounting, optional DMA channels/scatter tables, and current chip select.
- `struct chip_data` is per-`spi_device` state created by `pl022_setup()`. It caches CR0/CR1/CPSR/DMACR values, bytes-per-word, read/write access width, DMA enablement, and transfer type.
- SPI framework hooks include `pl022_setup()`, `pl022_cleanup()`, `pl022_transfer_one()`, `pl022_handle_err()`, `pl022_unprepare_transfer_hardware()`, and `pl022_cs_control()`.
- Hardware setup helpers include `load_ssp_default_config()`, `restore_state()`, `flush()`, `calculate_effective_freq()`, and `verify_controller_parameters()`.
- DMA support is conditionally compiled under `CONFIG_DMA_ENGINE` via `pl022_dma_autoprobe()`, `pl022_dma_probe()`, `configure_dma()`, `dma_callback()`, `terminate_dma()`, and `pl022_dma_remove()`.

## Control flow

Probe starts in `pl022_probe()`, obtains platform or DT-derived PL022 platform data, allocates a `spi_controller`, maps AMBA registers, enables the SSP clock, writes default controller registers, requests the IRQ, probes DMA channels, registers the SPI controller, and puts runtime PM.

Device setup enters `pl022_setup()`. It chooses controller data from `spi->controller_data`, DT properties, or `pl022_default_chip_info`; validates bus mode and FIFO trigger choices; calculates clock divisors; chooses byte access width; builds register values; and stores `chip_data` on the SPI device.

Transfers enter `pl022_transfer_one()`, load the current chip state, restore the cached register set, flush the FIFO, and select either `do_polling_transfer()` or `do_interrupt_dma_transfer()`. Polling repeatedly calls `readwriter()` until TX/RX pointers reach their ends. Interrupt mode enables SSP interrupts and uses `pl022_interrupt_handler()` to service FIFO events. DMA mode prepares RX/TX SG lists, submits both DMA descriptors, disables SSP interrupts, and completes through `dma_callback()`.

Removal unregisters the controller, restores default SSP registers, removes DMA channels if enabled, releases AMBA regions, and drops the controller reference. System and runtime PM suspend/resume integrate with SPI controller suspend, clock gating, and pinctrl state selection.

## Dependencies

The driver depends on AMBA bus registration, `linux/amba/pl022.h` platform data, common SPI controller APIs, clock APIs, MMIO accessors, IRQs, runtime/system PM, pinctrl PM states, and optional DMA engine/scatterlist support. DT parsing is used when OF is enabled and no platform data is present. Hardware definitions are local register offset and bitfield macros.

## Integration points

- Registered as an `amba_driver` named `ssp-pl022` using `subsys_initcall()`.
- AMBA IDs select ARM PL022, ST PL022, ST PL023, and LSI internal-CS variants.
- Exposes a SPI bus through `spi_register_controller()`.
- Uses SPI core controller hooks for setup, transfer, chip-select handling, cleanup, error handling, and runtime PM.
- Optional DMA channels may come from named DT DMA channels or platform-data DMA filter parameters.

## Risks

- `chip_data` encodes per-device register state; incorrect DT/platform controller data can produce unsupported modes, bad FIFO trigger levels, or invalid clock divisors.
- DMA operation requires paired RX/TX channels and allocates a dummy page for absent buffers; failures fall back or disable DMA, so performance can differ by platform configuration.
- Polling mode has a fixed timeout and depends on FIFO/busy status progressing correctly.
- The code supports several register layouts, including extended ST control registers and PL023 differences, so variant matching is critical.
- Internal chip-select handling is only available on specific vendor data and shares state through `cur_cs`.

## Test/build signals

Compile coverage depends on AMBA, SPI, PL022 platform headers, and optional `CONFIG_DMA_ENGINE`. Runtime probe logs include AMBA peripheral ID, mapped register range, DMA availability, and autosuspend settings. Functional signals are successful controller registration, SPI device setup without validation errors, transfer completion through polling/IRQ/DMA paths, and no FIFO overrun or timeout warnings from the interrupt/polling paths.
