# Research: sources/linux/drivers/i2c/busses/i2c-altera.c

## Purpose
This platform driver supports the Altera Soft IP I2C controller on OF-described systems. It implements an interrupt-driven master adapter with FIFO handling and clock programming.

## Important APIs/Data Structures
`struct altr_i2c_dev` holds the MMIO base, current `i2c_msg`, transfer counters, completion, clock, FIFO size, interrupt mask/status cache, mutex, and embedded `i2c_adapter`. `altr_i2c_algo` supplies master transfer and functionality callbacks.

## Control Flow
`altr_i2c_probe()` maps registers, gets IRQ and clock, reads `fifo-size` and `clock-frequency`, requests a threaded IRQ, enables the clock, initializes timing, and registers the adapter. `altr_i2c_xfer()` sends each message through `altr_i2c_xfer_msg()`, which initializes state, writes START/address, enables relevant interrupts, fills TX or starts RX, then waits for completion. The IRQ top half records enabled status; the threaded handler services TX/RX FIFOs, arbitration loss, NACK, RX overflow, and completion.

## Dependencies
The driver depends on platform devices, OF match data, MMIO access, clocks, threaded IRQs, completions, mutexes, and I2C core APIs. Kconfig requires OF plus an eligible architecture or compile testing.

## Integration Points
It matches `altr,softip-i2c-v1.0`, registers an adapter named from the platform device, and is built by `CONFIG_I2C_ALTERA`.

## Risks
The driver transfers messages sequentially, so combined-message semantics depend on controller STOP behavior. FIFO size and clock properties default when absent; invalid fast-mode-plus values are rejected. Interrupt masking and `isr_mutex` correctness are central to avoiding stale completions or unexpected interrupts.

## Test/Build Signals
Build with `CONFIG_I2C_ALTERA`. Runtime signals include clock enable, `Altera SoftIP I2C Probe Complete`, successful IRQ request, adapter registration, and transfer tests covering read, write, NACK, arbitration loss, RX overflow, timeout, and clock-frequency validation.
