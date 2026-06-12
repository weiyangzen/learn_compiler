# Research: sources/linux/drivers/spi/spi-stm32-ospi.c

## Purpose
Implements the STM32 OCTO SPI memory controller for STM32MP25-class hardware. It supports SPI memory operations, memory-mapped reads, autopoll status matching, optional DMA, GPIO-CS fallback message transfers, runtime PM, reset control, and up to two flash devices.

## Important APIs/data structures
`struct stm32_ospi` contains controller/device pointers, clock/reset resources, completions for status match and DMA, DMA channels, register and memory-map bases, saved CR/DCR state, per-CS prescalers, current functional mode, timeout, and a mutex. SPI memory hooks are `stm32_ospi_exec_op()`, `stm32_ospi_dirmap_create()`, `stm32_ospi_dirmap_read()`, and `stm32_ospi_poll_status()`. `stm32_ospi_transfer_one_message()` adapts regular SPI messages using GPIO chip select into OSPI data-only operations.

## Control flow
Probe first validates that the OF node has one or two SPI NOR/NAND flash children, allocates a host, maps register resources, requests IRQ, gets clock/reset resources, optionally maps a reserved memory region for memory-mapped reads, requests RX/TX DMA channels, configures DMA slave parameters, initializes the mutex, enables runtime PM, resets hardware, and registers the controller. Setup computes a per-CS prescaler and writes baseline CR/DCR configuration. `exec_op` resumes PM, locks, selects indirect read or write mode, and calls `stm32_ospi_send()`. Send programs CS selection, functional mode, data length, prescaler, instruction/address/data bus widths, dummy cycles, opcode, address, optional status-match mode, data movement, and command completion. Data movement uses memory-mapped copy for dirmap reads within range, DMA for sufficiently large DMA-capable buffers, or FIFO polling otherwise. Errors, autopoll failures, and memory-map reads trigger an abort sequence.

## Dependencies
Depends on SPI memory APIs, DMAEngine, GPIO descriptors, OF child parsing and reserved-memory mapping, reset controllers, clocks, pinctrl PM, runtime PM, IRQ completions, and MMIO polling. DMA is optional unless channel request returns probe deferral.

## Integration points
Binds to `st,stm32mp25-ospi`. It advertises dual/quad/octal RX and TX, half-duplex, GPIO descriptors, two chip selects, `mem_ops`, and a regular `transfer_one_message` path for selected GPIO-CS users. It integrates with SPI NOR/NAND through `spi-mem` and with runtime/system PM by saving/restoring CR/DCR and controlling reset/clock state.

## Risks
Only flash child nodes compatible with `jedec,spi-nor` or `spi-nand` are accepted, so non-flash SPI memory clients are rejected at probe. Memory-mapped reads always abort after access to stop prefetching; abort timeouts are logged but the main return value can still be dominated by the earlier error. DMA fallback silently uses polling if DMA transfer setup fails. The send path's `DCR2` prescaler update ORs in the new field rather than clearing it first, which depends on prior register state not carrying stale prescaler bits.

## Test/build signals
Build signals include SPI_MEM, DMAEngine, reset, reserved memory, GPIO descriptor, PM runtime, and OF. Runtime validation should cover one and two flash children, indirect read/write/status polling, dirmap reads within and beyond memory-map bounds, DMA and polling paths, octal/quad/dual bus widths, GPIO-CS message fallback with dummy transfer merging, reset and suspend/resume restoration.
