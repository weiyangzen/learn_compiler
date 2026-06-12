# Research: sources/linux/drivers/spi/spi-atmel.c

## Purpose
`spi-atmel.c` is the classic Atmel AT32/AT91 SPI controller driver. It supports controller revisions with PIO, FIFO-assisted PIO, DMAengine, or older PDC transfers, plus extensive chip-select and clock-polarity handling for AT91 errata.

## Important APIs and Data Structures
- `struct atmel_spi` stores locks, MMIO, clocks, IRQ, current transfer state, DMA/PDC resources, capabilities, FIFO size, native-CS bookkeeping, and runtime state.
- `struct atmel_spi_caps` records revision-derived support for SPI v2, WDRBT, DMA, and PDC.
- `struct atmel_spi_device` caches the per-device CSR value.
- Transfer engines include `atmel_spi_next_xfer_single()`, `atmel_spi_next_xfer_fifo()`, `atmel_spi_next_xfer_dma_submit()`, and `atmel_spi_pdc_next_xfer()`.
- IRQ handlers are split between `atmel_spi_pio_interrupt()` and `atmel_spi_pdc_interrupt()`.

## Control Flow
Probe selects pins, gets IRQ and clocks, allocates the host, maps registers, detects capabilities from `SPI_VERSION`, configures DMA or PDC if available, requests the appropriate IRQ handler, enables clocks, reads optional FIFO size, resets/enables the controller, enables runtime PM, and registers the host.

Setup validates active-high CS rules, chooses a native CS when GPIO CS is used, computes CSR bits for word size, CPOL/CPHA, CSAAT, and word delay, and caches them in controller state. `set_cs` maps SPI core CS level semantics to activation/deactivation. Activation writes CSR/PCS state, handles old controller polarity constraints, and may send a dummy byte before asserting GPIO CS when clock polarity changes.

`atmel_spi_one_transfer()` rejects per-transfer BPW changes, optionally maps buffers for PDC, sets transfer speed, initializes remaining bytes, and repeatedly submits chunks through PDC, DMA, FIFO PIO, or single-word PIO. It waits for a completion with a SPI-core-derived timeout, cleans up DMA/PDC state on errors, unmaps PDC buffers, disables PDC transfer, and returns the saved status. PIO IRQs drain RX data and complete each chunk; overrun interrupts abort the transfer.

## Dependencies
- SPI core, DMAengine, IRQs, completions, spinlocks, pinctrl, GPIO descriptors, runtime/system PM, clock framework, and tracepoints.
- OF compatible `atmel,at91rm9200-spi`.
- Optional `spi_gclk` and optional `atmel,fifo-size` property.

## Integration Points
- Built through `CONFIG_SPI_ATMEL` as `spi-atmel.o`.
- Host supports 4 native chip-selects, GPIO CS descriptors, 8-16 bits per word, CPOL/CPHA/CS_HIGH, and `SPI_CONTROLLER_MUST_RX | SPI_CONTROLLER_MUST_TX`.
- DMA is used for transfers of at least 16 bytes when available; older revisions use PDC.
- Runtime PM auto-suspends after 2000 ms.

## Risks
- Per-transfer `bits_per_word` changes are not supported if they differ from setup-time CSR.
- The native-CS allocation check for GPIO CS is subtle and errata-driven; regressions can break active-high or GPIO-chip-select devices.
- DMA, PDC, and FIFO paths have different completion/error handling, increasing maintenance risk.
- PDC uses explicit DMA mapping and legacy register programming with a 65535-byte chunk limit.
- Clock resume paths enable clocks, reinitialize, disable, then rely on runtime state; PM ordering should be tested carefully.

## Test and Build Signals
- Build signal: `CONFIG_SPI_ATMEL` selects `spi-atmel.o`.
- Probe needs MMIO, IRQ, `spi_clk`, optional `spi_gclk`, optional DMA channels, and optional FIFO-size DT property.
- Tests should cover PIO, FIFO PIO, DMA, and PDC-capable builds; 8- and 16-bit transfers; overrun handling; GPIO and native CS; CPOL transitions requiring dummy transfer; runtime suspend/resume; and DMA fallback or defer cases.
