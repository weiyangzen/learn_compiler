# Research: sources/linux/drivers/spi/spi-sh-msiof.c

## Purpose

This file implements the SuperH/Renesas MSIOF SPI controller. It supports host and target modes, native/GPIO chip selects, 3-wire mode, LSB-first transfers, variant-specific FIFO sizes and bits-per-word masks, PIO transfers, optional DMA using bounce pages, and system PM.

## Important APIs and Data Structures

- `struct sh_msiof_chipdata` describes variant bits-per-word support, TX/RX FIFO sizes, controller flags, minimum divisor power, and quirks.
- `struct sh_msiof_spi_priv` stores controller, MMIO map, clock, platform info, completions, FIFO sizes, DMA bounce pages and mapped addresses, chip-select initialization state, and target-abort state.
- Controller callbacks include `setup`, `prepare_message`, `target_abort`, and `transfer_one`.
- Numerous FIFO read/write helpers handle 8/16/32-bit, unaligned, and swapped access forms.

## Control Flow

Probe rejects nodes used as MSIOF-I2S, selects chipdata from OF or platform ID, parses platform/DT info, allocates host or target controller, maps registers, requests IRQ, enables runtime PM, applies FIFO overrides, fills controller capabilities, requests optional DMA resources, and registers the controller.

`prepare_message()` programs pin/CS behavior before assertion. `transfer_one()` resets registers, programs clock in host mode, attempts DMA for long enough transfers, packs smaller word sizes into 32-bit DMA bounce pages when needed, and falls back to PIO. PIO transfers program mode registers, write TX FIFO, start the block, wait for completion, read RX FIFO, clear status, and stop hardware. DMA uses separate RX/TX completions and waits for TX DMA, RX DMA, and final TX-empty events as appropriate.

## Dependencies

The driver depends on the SPI core, Renesas/SuperH MSIOF platform header definitions, clocks, OF graph parsing, runtime PM, IRQs, completions, DMA engine, DMA mapping, shdma compatibility filtering, unaligned helpers, and MMIO polling.

## Integration Points

OF compatible entries select SH mobile, R-Car Gen2/Gen3/Gen4, R8A7795, and deprecated SH MSIOF variants. DT properties configure host/target mode, chip-select count, FIFO overrides, DTDL, and SYNCDL. Platform ID `"spi_sh_msiof"` remains supported. System PM delegates to SPI controller suspend/resume.

## Risks

DMA supports only 32-bit words, so 8/16-bit transfers require packing and swapping through single-page bounce buffers; very large transfers are chunked. Target mode uses interruptible completions and abort flags. Delay parameters are accepted only in specific encodings; invalid DTDL/SYNCDL silently fall back to zero after warnings. DMA is optional and failure falls back to PIO, changing performance and timing.

## Test and Build Signals

The driver registers via `module_platform_driver(sh_msiof_spi_drv)`. Probe diagnostics include missing device info, missing clock, IRQ request failure, DMA fallback, and controller registration failure. Runtime diagnostics include low requested clock errors, start/stop hardware failures, completion timeouts, target interruption, and DMA fallback warnings.
