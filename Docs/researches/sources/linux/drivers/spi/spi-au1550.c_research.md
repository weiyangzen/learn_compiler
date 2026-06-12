# Research: sources/linux/drivers/spi/spi-au1550.c

## Purpose
`spi-au1550.c` is a SPI bitbang-style controller driver for the Au1550/Au12x0/Au1300 PSC SPI block. It supports interrupt-driven PIO for 4-24 bit words and optional Au1xxx DBDMA acceleration for 4-8 bit transfers.

## Important APIs and Data Structures
- `struct au1550_spi` embeds `struct spi_bitbang`, maps PSC registers, stores transfer counters/buffers, selected RX/TX word callbacks, selected transfer engine, completion, DBDMA channel IDs, temporary RX DMA buffer, host pointer, platform data, and MMIO reservation.
- `au1550_spi_bits_handlers_set()` chooses DMA or PIO callbacks based on bits-per-word and DMA availability.
- Macro-generated `au1550_spi_rx_word_*()` and `au1550_spi_tx_word_*()` implement 8-, 16-, and 24-bit PIO word access.
- `au1550_spi_dma_txrxb()` and `au1550_spi_pio_txrxb()` are the transfer backends called by the bitbang framework.

## Control Flow
Module init checks the Alchemy CPU type and optionally registers an 8-bit memory DBDMA device, then registers the platform driver. Probe allocates a SPI host, requires platform data, discovers IRQ/DMA/MMIO resources, reserves and maps PSC registers manually, initializes bitbang callbacks, allocates DBDMA channels/rings and a temporary RX buffer when enabled, requests the IRQ, computes min/max speeds from platform main clock, initializes the PSC in SPI mode, and starts `spi_bitbang`.

Chip-select activation updates handlers, disables the PSC while mode, polarity, phase, bit order, DMA-disable, word length, and baud fields are changed, waits for device-ready, then calls platform `activate_cs`. Setup-transfer performs similar clock/word-length programming and resets FIFOs/events. DMA transfers map TX/RX buffers, use a temporary RX buffer when the caller is TX-only, start RX then TX DBDMA channels, unmask events, start the PSC transfer, wait for completion from IRQ, stop channels, sync/unmap buffers, and return transferred bytes. PIO fills the TX FIFO, starts the PSC, and IRQ callbacks read RX FIFO, write more TX data after reads, handle TX underflow by restarting, and complete when RX length is reached.

## Dependencies
- SPI bitbang framework and SPI core.
- Au1xxx architecture headers and DBDMA APIs.
- Platform data `struct au1550_spi_info`, including `mainclk_hz`, `num_chipselect`, and optional CS callbacks.
- Manual MMIO reservation/mapping, IRQ API, DMA mapping API, and completions.

## Integration Points
- Built through `CONFIG_SPI_AU1550` as `spi-au1550.o`.
- Module parameter `usedma` controls optional DBDMA use.
- Host supports `SPI_CPOL`, `SPI_CPHA`, `SPI_CS_HIGH`, `SPI_LSB_FIRST`, and 4-24 bits per word.
- Platform data owns actual chip-select assertion/deassertion.

## Risks
- The driver is platform-data and architecture-specific, so it is not OF/devm-modernized.
- DMA mapping error paths log errors but continue far enough that invalid DMA addresses could be used.
- DMA is limited to 8-bit device width; wider words always fall back to PIO.
- Completion waits have no explicit timeout, so hardware/IRQ failure can hang a transfer.
- TX-only DMA uses the RX temporary buffer as both RX sink and TX source when no TX buffer exists, which is unusual and requires careful cache synchronization.

## Test and Build Signals
- Build signal: `CONFIG_SPI_AU1550` selects `spi-au1550.o`.
- Module loads only on Au1550/Au1200/Au1300 CPU types.
- Probe requires platform data, IRQ, MMIO, and optional two DMA resources plus a DMA mask.
- Tests should cover PIO and DMA module-parameter modes, 4/8/16/24-bit words, LSB-first, TX-only/RX-only/full-duplex transfers, platform CS callbacks, DBDMA error events, TX-underflow restart, and remove cleanup of IRQ/MMIO/DMA resources.
