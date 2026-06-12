# Research: sources/linux/drivers/spi/spi-sunplus-sp7021.c

## Purpose
`spi-sunplus-sp7021.c` implements the Sunplus SP7021 SPI controller in both host and target mode. Host mode performs full-duplex FIFO transfers through the controller's master register bank, while target mode programs the slave DMA engine and waits for target interrupts. The driver registers one SPI controller instance selected by the `spi-slave` device property.

## Important APIs/Data Structures
The central state is `struct sp7021_spi_ctlr`, holding the parent device, `spi_controller`, master/slave MMIO bases, cached transfer config, mode, IRQs, clock, reset control, a buffer mutex, completions for host and target interrupts, current byte counters, FIFO unit size, and current TX/RX buffers.

Important callbacks include `sp7021_spi_controller_prepare_message()`, `sp7021_spi_host_transfer_one()`, `sp7021_spi_target_transfer_one()`, and `sp7021_spi_target_abort()`. Host helpers `sp7021_spi_host_wb()` and `sp7021_spi_host_rb()` push/pull FIFO bytes. Target helpers map single DMA buffers and program slave DMA control, length, and address registers.

## Control Flow
Probe determines host versus target mode, allocates the matching controller type, configures mode bits and transfer callbacks, maps `"master"` and `"slave"` register resources, requests `"master_risc"` and `"slave_risc"` IRQs, enables the clock, deasserts reset, registers cleanup for reset assertion, enables runtime PM, then registers the controller.

Host message preparation resets the full-duplex engine and builds `xfer_conf` from CPOL, CPHA, CS polarity, LSB-first, FIFO unit fields, and clock divisor. Each host transfer is split into chunks no larger than 255 bytes. For every chunk, the driver locks the buffer state, primes TX FIFO, writes transfer lengths and start bit, waits up to one second for `isr_done`, clears status/config bits, and unlocks. The host IRQ reads FIFO status, drains RX, fills TX, and completes when finish or transfer length exhaustion is observed.

Target transfers accept only TX-only or RX-only operations, map the client buffer for DMA, program slave DMA registers, wait for the completion, then unmap. The target IRQ acknowledges data-ready and completes `target_isr`, while abort completes both target and host completions.

## Dependencies
This driver uses platform resources, OF properties, `clk`, reset controller, runtime PM, DMA mapping for target buffers, IRQs, completions, mutexes, and the SPI host/target allocation APIs.

## Integration Points
The OF compatible is `sunplus,sp7021-spi`. Resource names must provide master/slave register windows and master/slave IRQs. In host mode the controller advertises 8-bit words, full-duplex mandatory RX/TX, GPIO CS descriptors, and 40 kHz to 25 MHz speed. In target mode it advertises half-duplex operation and implements `target_abort`.

## Risks
Host transfer code assumes both `xfer->tx_buf` and `xfer->rx_buf` are present because host flags force both directions; callers that bypass those expectations would hit pointer arithmetic on NULL. Target mode completion naming is subtle: TX reinitializes `target_isr` but waits on `isr_done`, while RX waits on `isr_done`; this should be validated against hardware interrupt routing. System resume calls `clk_prepare_enable()` even though the clock was acquired with `devm_clk_get_enabled()`, so clock enable balance deserves review. Transfers are chunked at 255 bytes and protected by a mutex, but timeout cleanup does not reset the hardware beyond status writes.

## Test/Build Signals
Build coverage should include both `CONFIG_SPI_SLAVE`-capable paths and runtime PM. Runtime signals include successful resource lookup by name, host full-duplex loopback in 1-byte, 16-byte, 255-byte, and multi-chunk sizes, timeout handling, target TX-only/RX-only DMA, abort behavior, reset assertion on suspend, and resume with clock/reset restored.
