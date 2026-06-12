# Research: sources/linux/drivers/i2c/busses/i2c-owl.c

## Purpose
`i2c-owl.c` implements the Actions Semiconductor Owl SoC I2C platform driver for S500/S700/S900 controllers. It provides interrupt-driven and atomic polling transfers, FIFO setup, fixed-frequency divider programming, and adapter quirks for the controller's combined-message format.

## Important APIs/Data Structures
`struct owl_i2c_dev` holds the adapter, active message, completion, clock, spinlock, MMIO base, input clock rate, bus frequency, message index, and transfer error. Key functions are `owl_i2c_reset()`, `owl_i2c_reset_fifo()`, `owl_i2c_set_freq()`, `owl_i2c_xfer_data()`, `owl_i2c_interrupt()`, `owl_i2c_check_bus_busy()`, `owl_i2c_xfer_common()`, and `owl_i2c_probe()`.

The adapter algorithm provides normal `.xfer`, `.xfer_atomic`, and functionality. Quirks allow combined transfers only when write-first, with a first message up to six bytes and data messages up to 240 bytes.

## Control Flow
Probe maps MMIO, gets the IRQ, reads `clock-frequency` defaulting to 100 kHz, accepts only 100 kHz or 400 kHz, enables the clock, records the clock rate, initializes completion and spinlock, configures the adapter, requests the IRQ, and registers the adapter.

Each transfer resets the controller, programs the divider, resets FIFOs, waits for bus idle, checks arbitration lost, enables IRQs unless atomic, builds a controller command, preloads address and optional internal address bytes for repeated-start operations, preloads TX FIFO for writes, configures ignore-NACK behavior, and starts the command. Non-atomic mode waits for interrupt completion; atomic mode polls the FIFO status for command-complete or NACK. `owl_i2c_xfer_data()` handles NACK, bus error, RX FIFO drain, and TX FIFO refill, and the common path disables the controller on exit.

## Dependencies
The file depends on platform devices, OF, clocks, interrupts, completions, spinlocks, MMIO accessors, polling helpers, and the I2C core.

## Integration Points
OF compatibles are `actions,s500-i2c`, `actions,s700-i2c`, and `actions,s900-i2c`. The `clock-frequency` property is limited to standard and fast mode. The adapter name is `OWL I2C adapter`, and the platform driver prefers asynchronous probe.

## Risks
The RX FIFO loop checks `OWL_I2C_FIFOSTAT_RFE` in a way that is easy to misread because the symbol name suggests empty; changes must be validated against hardware semantics. The controller is reset for every transfer, which simplifies state but can hide persistent bus errors. Atomic mode bypasses interrupt completion and must still call `owl_i2c_xfer_data()` to populate buffers. Combined-message support is limited to the controller's internal-address model, not arbitrary I2C message sequences.

## Test/Build Signals
Build with OF, clock, IRQ, and I2C support. Runtime validation includes probe on S500/S700/S900 compatible nodes, 100 kHz and 400 kHz operation, simple read/write transfers, combined write-then-read transfers, atomic transfer users, FIFO full/empty behavior, ignored NACK behavior, and timeout paths that send STOP and disable the controller.
