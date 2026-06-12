# Research: sources/linux/drivers/spi/spi-ti-qspi.c

## Purpose
`spi-ti-qspi.c` implements the Texas Instruments QSPI controller for DRA7xxx/AM4372-style systems. It supports normal half-duplex SPI message transfers and optimized `spi-mem` read operations through a memory-mapped flash window, optionally accelerated by DMA memcpy or a bounce buffer.

## Important APIs/Data Structures
`struct ti_qspi` holds completion, list mutex, SPI host, register and memory-map bases, memory-map size/physical address, syscon regmap data for chip-select memory mapping, functional clock, saved clock-control context, DMA bounce buffer and RX DMA channel, cached command/device-control words, and memory-map state. `struct ti_qspi_regs` currently saves the clock-control register.

Important callbacks include `ti_qspi_setup()`, `ti_qspi_start_transfer_one()`, and `ti_qspi_exec_mem_op()` through `ti_qspi_mem_ops`. Helpers program the clock divider, poll busy/write-complete status, write/read FIFO data registers in 8/16/32-bit widths, switch memory-map mode, set up memory-map read opcodes, and perform DMA memcpy from the mapped flash window.

## Control Flow
Probe allocates a SPI host, configures half-duplex mode, BPW masks, normal message callback, and spi-mem ops, reads `num-cs` and `spi-max-frequency`, maps `qspi_base` and optional `qspi_mmap`, gets the IRQ number, initializes the mutex, discovers optional `syscon-chipselects`, gets the functional clock, enables runtime PM autosuspend, attempts to allocate a DMA memcpy channel and 64 KiB bounce buffer, maps the memory window for PIO fallback if needed, initializes memory-map state, and registers the controller.

Normal message transfer builds device-control bits from CPOL/CPHA/CS_HIGH, computes frame length capped at 4096 words, writes command CS/frame fields, disables memory-map mode if active, then iterates transfers under `list_lock`, setting word length, clock, and invoking read/write helpers. `spi-mem` optimized reads validate address/length, enable memory-map mode for the current CS, program setup registers, and copy data either through scatter-gather DMA, bounce-buffer DMA, or `memcpy_fromio()`.

## Dependencies
The driver uses SPI core, `spi-mem`, platform/OF resources, clocks, runtime PM, DMAengine memcpy, OMAP DMA header inclusion, DMA mapping, syscon/regmap, MMIO, mutexes, completions, and memory resource handling.

## Integration Points
OF compatibles are `ti,dra7xxx-qspi` and `ti,am4372-qspi`. Resource names may be `qspi_base` and `qspi_mmap`; fallback numeric resources are supported. `syscon-chipselects` integrates memory-map CS selection through regmap. SPI-mem consumers use `exec_op` and `adjust_op_size`, while regular SPI devices use `transfer_one_message`.

## Risks
The source snapshot has duplicated lines in `qspi_write_msg()` debug logging and duplicated `if (spi->mode & SPI_CS_HIGH)` in normal transfer setup, which are build/readability risk signals. The `devm_clk_get()` error path logs but does not immediately return in the visible code, so a later `clk_get_rate()` could see an error pointer if not corrected elsewhere. The IRQ is acquired but no request handler is visible; transfers use polling/completions for DMA rather than QSPI IRQ completion. DMA wait timeout uses `msecs_to_jiffies(len)`, making timeout proportional to byte count and potentially too short for small transfers or very long for large chunks.

## Test/Build Signals
Build tests should include `CONFIG_SPI_MEM`, DMAengine, regmap/syscon, and OF resource variants. Runtime tests should cover normal 8/16/32-bit transfers, dual/quad read commands, frame-length capping at 4096 words, memory-map reads inside and outside the mapped window, DMA SG and bounce-buffer paths, PIO memory-map fallback, syscon CS switching, runtime PM context restore, and behavior when DMA or mmap resources are absent.
