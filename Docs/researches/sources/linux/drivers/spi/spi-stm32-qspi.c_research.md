# Research: sources/linux/drivers/spi/spi-stm32-qspi.c

## Purpose
Implements the STM32 Quad SPI memory controller for STM32F469-compatible hardware. It supports indirect SPI memory commands, memory-mapped reads, automatic status polling, optional DMA, dual-flash mode, GPIO-CS message transfers, and runtime/system PM.

## Important APIs/data structures
`struct stm32_qspi` holds device/controller state, register and memory-map bases, clock, per-flash CS/prescaler data, status-match and DMA completions, DMA channels, saved CR/DCR registers, timeout, and a mutex. `struct stm32_qspi_flash` stores the selected hardware CS and prescaler. SPI memory operations are implemented by `stm32_qspi_exec_op()`, `stm32_qspi_dirmap_create()`, `stm32_qspi_dirmap_read()`, and `stm32_qspi_poll_status()`.

## Control flow
Probe allocates the controller, maps named `qspi` and `qspi_mm` resources, validates memory-map size, requests IRQ, initializes match completion, enables clock and optional reset, sets up DMA channels, initializes the mutex, configures controller mode bits and memory ops, enables runtime PM, and registers the controller. Setup computes per-device prescaler and stores CS, handles optional dual-flash mode when octal mode bits and `cs-gpios` are present, writes baseline CR/DCR, and releases PM. Each `exec_op` or dirmap read resumes PM, locks, chooses indirect read/write or memory-mapped mode, and calls `stm32_qspi_send()`. Send programs prescaler and flash select, data length, instruction/address/dummy/data bus widths, opcode, address, optional status-poll match registers, data movement through memory-map/DMA/polling, command completion, and abort-on-error or memory-map prefetch stop.

## Dependencies
Depends on SPI memory APIs, DMAEngine, GPIO descriptors, named platform resources, clocks, reset controls, pinctrl, runtime PM, IRQ completions, and MMIO polling. It uses `spi_controller_dma_map_mem_op_data()` for DMA-safe SPI memory buffers.

## Integration points
Binds to `st,stm32f469-qspi` and registers a SPI memory host with two possible chip selects. It supports dual/quad RX/TX and octal mode flags for dual-flash configuration, uses GPIO descriptors for regular SPI-message fallback, and serves SPI NOR/NAND clients through `spi-mem`.

## Risks
The regular `transfer_one_message` path requires a GPIO chip select and returns `-EOPNOTSUPP` otherwise. Dual-flash mode is tied to octal mode flags plus `cs-gpios`, and setup rejects that configuration if GPIO CS descriptors are absent. Memory-mapped reads always abort after the access to stop prefetching, so abort reliability is important. DMA setup falls back to polling for most non-defer errors, which can mask performance regressions.

## Test/build signals
Build signals include SPI_MEM, DMAEngine, reset, GPIO descriptor, OF, and PM runtime support. Runtime tests should include SPI NOR read ID/read/program/erase, status-poll matching, dirmap reads through `qspi_mm`, indirect fallback when offsets exceed the map, DMA and polling paths, dual-flash setup rejection/acceptance, GPIO-CS message fallback, and suspend/resume CR/DCR restoration.
