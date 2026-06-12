# Research: sources/linux/drivers/staging/axis-fifo/axis-fifo.c

## Purpose
Implements a misc character-device driver for the Xilinx AXI-Stream FIFO memory-mapped IP core. It lets userspace read and write whole AXI-stream packets through `read()`, `write()`, and `poll()` while handling interrupts and debugfs register visibility.

## Important APIs/Data Structures
`struct axis_fifo` stores MMIO base, FIFO depths, RX/TX enable flags, wait queues, read/write mutexes, miscdevice metadata, and debugfs state. Register offset and interrupt bit macros map the Xilinx core. File operations are `axis_fifo_open()`, `axis_fifo_read()`, `axis_fifo_write()`, and `axis_fifo_poll()`. Platform hooks are `axis_fifo_probe()` and `axis_fifo_remove()`.

## Control Flow
Probe allocates state, maps MMIO, parses DT width/depth/enable properties, resets the IP, requests IRQ, allocates an ID, registers `/dev/axis_fifoN`, and creates debugfs `regs`. Reads wait for RX occupancy, read packet length, validate user buffer and word alignment, drain words into a temporary buffer, and copy to userspace. Writes validate 32-bit alignment and FIFO capacity, wait for transmit vacancy, copy from userspace, write data words, then write the transmit length register. IRQ wakes read/write wait queues and logs error interrupts.

## Dependencies
Depends on platform devices, OF matching, MMIO accessors, miscdevice, debugfs, wait queues, mutexes, IRQ handling, polling, IDA allocation, and userspace copy helpers. Device Tree must provide compatible, register, interrupt, data width, FIFO depth, and enable properties.

## Integration Points
Selected by `CONFIG_XIL_AXIS_FIFO`, matched from Device Tree compatible strings, exposed as a misc character device and debugfs directory. Userspace consumes it as packet-oriented FIFO I/O.

## Risks
Only 32-bit data width and store-forward style packet transfers are supported. Reads flush remaining RX data on user-buffer or alignment errors. TX packet length is limited to `tx_fifo_depth - 4`; bad DT depth values could underflow this check. IRQ handler clears all interrupt bits, so error reporting and event coalescing are simple but lossy. Debugfs removal removes only the top directory entry rather than a recursive tree if more files are added later.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/staging/axis-fifo/axis-fifo.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.
