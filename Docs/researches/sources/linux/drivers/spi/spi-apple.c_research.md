# Research: sources/linux/drivers/spi/spi-apple.c

## Purpose
`spi-apple.c` is a platform SPI controller driver for Apple SoC SPI blocks. It registers a single-chip-select SPI host, configures Apple-specific MMIO registers, and transfers words through controller FIFOs using either short polling waits or interrupt/completion waits.

## Important APIs and Data Structures
- `struct apple_spi` stores the MMIO base, enabled bus clock, and completion used by the IRQ path.
- Register helpers `reg_read()`, `reg_write()`, and `reg_mask()` centralize relaxed MMIO access.
- SPI controller callbacks are `apple_spi_prepare_message()`, `apple_spi_set_cs()`, and `apple_spi_transfer_one()`.
- FIFO helpers `apple_spi_tx()` and `apple_spi_rx()` move 1-, 2-, or 4-byte words according to `bits_per_word`.
- `apple_spi_irq()` services FIFO and transfer-complete interrupt flags by disabling enabled IRQ sources and completing the current wait.

## Control Flow
Probe allocates a devm SPI host, maps registers, enables the clock, requests the IRQ, initializes controller defaults, enables runtime PM, and registers the SPI controller. `apple_spi_init()` leaves chip select inactive, resets FIFOs, selects IRQ mode, chooses 8-bit words by default, disables IRQ sources, and clears delay registers.

For each message, `prepare_message` applies CPOL, CPHA, and LSB-first flags to `APPLE_SPI_CFG`. `set_cs` directly updates the CS bit in `APPLE_SPI_PIN`.

`transfer_one` derives bytes-per-word, resets and clears FIFOs/interrupt status, programs TX/RX word counts, primes TX FIFO, starts the transfer, and loops until all requested TX/RX completion flags are seen. The wait mode is chosen by `apple_spi_prep_transfer()`: very short expected waits are polled, otherwise FIFO/transfer interrupt bits are enabled and the completion is awaited. After completion, it retries a bounded RX drain to catch a delayed final word, reports residual TX/RX counts, warns on FIFO overflow/underrun flags, and stops the controller.

## Dependencies
- Linux SPI core: `devm_spi_alloc_host()`, `devm_spi_register_controller()`, `spi_controller_get_devdata()`.
- Platform/OF device infrastructure and compatible strings `apple,t8103-spi` and `apple,spi`.
- Clock framework via `devm_clk_get_enabled()` and `clk_get_rate()`.
- IRQ and completion APIs for non-polled transfers.
- Runtime PM is enabled through `devm_pm_runtime_enable()` and `ctlr->auto_runtime_pm`.

## Integration Points
- Built through `CONFIG_SPI_APPLE` as `spi-apple.o`.
- Exposes `mode_bits` for `SPI_CPHA`, `SPI_CPOL`, and `SPI_LSB_FIRST`; supports `SPI_BPW_RANGE_MASK(1, 32)`.
- Uses `use_gpio_descriptors = true` but has only one native chip select.
- `ctlr->bus_num = pdev->id`, so platform device numbering can affect bus numbering.

## Risks
- `t->len` is converted to whole words by division; callers rely on SPI core validation to avoid non-integral word lengths.
- Clock divider is clamped at `APPLE_SPI_CLKDIV_MAX`, so a requested very low speed may silently run faster than requested.
- RX completion can precede the last FIFO word; the bounded retry loop handles normal cases but only logs if data remains.
- FIFO overrun/underrun are `WARN_ON()` diagnostics, not explicit transfer errors after the fact.
- Polling timeout uses jiffies and a fixed 200 ms ceiling based on controller assumptions.

## Test and Build Signals
- Build signal: `sources/linux/drivers/spi/Makefile` maps `CONFIG_SPI_APPLE` to `spi-apple.o`.
- Device-tree match coverage should include Apple SPI nodes using the compatible table.
- Useful runtime tests include 8/16/32-bit transfers, CPOL/CPHA/LSB-first modes, TX-only, RX-only, full-duplex-like paired TX/RX transfers, timeout injection, and IRQ-vs-poll behavior around the short-transfer threshold.
