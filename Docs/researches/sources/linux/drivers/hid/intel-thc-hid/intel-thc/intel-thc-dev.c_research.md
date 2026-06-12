# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.c

## Purpose
`intel-thc-dev.c` is the core Intel Touch Host Controller hardware access layer. It creates the `struct thc_device`, wraps THC MMIO in a regmap, clears stale controller state, configures SPI or I2C THC ports, handles PIO transactions, configures interrupts and LTR, dispatches interrupt causes, and programs the THC I2C sub-IP.

## Important APIs/Data Structures
The public exported API is the set declared in `intel-thc-dev.h`: `thc_dev_init()`, PIO helpers, interrupt helpers, port selection, SPI configuration, I2C sub-IP setup/save/restore, and I2C Rx feature toggles. Internally, `thc_regmap_cfg` limits register access to common and MMIO THC ranges. PIO is implemented with `prepare_pio()`, `pio_start()`, `pio_wait()`, and `pio_complete()`. The file stores runtime state in `struct thc_device`: bus lock, port type, wait queues, DMA context, PIO interrupt support, SPI performance delay, and I2C feature state.

## Control Flow
Initialization allocates `struct thc_device`, initializes regmap over MMIO, clears hardware state, initializes locks/wait queues, then creates the DMA context via `thc_dma_init()`. PIO read/write calls validate buffers, take `thc_bus_lock`, program opcode/address/byte count, start sequencing, poll completion, then optionally read result words. `thc_interrupt_config()` clears stale status, enables error reporting, enables non-DMA device interrupts, selects edge or level behavior based on port type, and programs SPI interrupt field extraction. `thc_interrupt_handler()` checks non-DMA, transaction, fatal, PIO, RXDMA, SWDMA, TXDMA, and I2C sub-IP status in priority order, acknowledges registers, and wakes DMA wait queues. I2C sub-IP initialization disables the I2C core, programs target/speed/FIFO/DMA thresholds, re-enables it, then allocates a save buffer.

## Dependencies
This file depends on Linux regmap, bitfield helpers, MMIO accessors, mutex/wait-queue primitives, and module exports. It consumes register definitions from `intel-thc-hw.h` and data/API contracts from `intel-thc-dev.h` and `intel-thc-dma.h`.

## Integration Points
Higher-level Intel THC HID transport drivers call these exports to select SPI/I2C mode, configure bus parameters, perform register PIO, configure DMA, handle IRQ top/bottom processing, and preserve I2C state across power transitions. `thc_interrupt_handler()` integrates directly with DMA completion in `intel-thc-dma.c` by setting `write_done`/`swdma_done` and waking wait queues.

## Risks
PIO and DMA share `thc_bus_lock`; missing lock discipline in callers could interleave hardware sequences. `thc_interrupt_quiesce()` polls for the hardware quiesce status both when quiescing and unquiescing, so timeout behavior is hardware-sensitive. I2C save/restore assumes `thc_i2c_subip_init()` allocated `i2c_subip_regs`. Many operations are register side effects with little local recoverability if firmware or hardware exposes unexpected state.

## Test/Build Signals
Build coverage should include the Intel THC module namespace exports and all included headers. Runtime signals are dev_err/dev_warn messages for PIO timeouts, unsupported SPI frequency, transaction/fatal interrupt causes, I2C sub-IP PIO failures, and SW/TX DMA completion wakeups. Hardware validation should exercise SPI and I2C modes, PIO read/write, IRQ dispatch, suspend/resume I2C register save/restore, and I2C Rx max-size/delay toggling.
