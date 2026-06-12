# Research: sources/linux/drivers/i2c/busses/i2c-aspeed.c

## Purpose
This platform driver supports Aspeed AST2400/AST2500/AST2600 I2C bus controllers. It implements interrupt-driven master transfers, optional slave-mode handling, bus recovery, clock setup, and reset integration.

## Important APIs/Data Structures
`struct aspeed_i2c_bus` embeds the `i2c_adapter`, MMIO base, reset control, spinlock, completion, clock calculation callback, master/slave state machines, transfer message pointers, counters, errors, and multi-master flag. `aspeed_i2c_algo` provides `.xfer`, `.functionality`, and optional slave registration callbacks.

## Control Flow
Probe maps MMIO, reads the parent clock, gets reset control, reads `bus-frequency`, selects clock calculation by compatible string, initializes registers, requests IRQ, and registers the adapter. `aspeed_i2c_master_xfer()` initializes transaction state, optionally recovers a busy bus, starts the first message, and waits for completion. The IRQ handler acknowledges interrupts, dispatches to master and slave state handlers, starts pending master commands after slave activity, and completes transfers on STOP, recovery, or errors.

## Dependencies
The driver depends on platform/OF matching, clocks, reset controls, MMIO, IRQs, spinlocks, completions, and optional `CONFIG_I2C_SLAVE`.

## Integration Points
It matches `aspeed,ast2400-i2c-bus`, `aspeed,ast2500-i2c-bus`, and `aspeed,ast2600-i2c-bus`, and is built by `CONFIG_I2C_ASPEED`. Slave events are delivered with `i2c_slave_event()`.

## Risks
The driver has complex master/slave interrupt interleaving, especially in multi-master mode and pending master state. Timeout recovery may reset the controller. `I2C_M_RECV_LEN` mutates message length after the first received byte and must validate SMBus block limits. Clock divider clamping can produce lower-than-requested speeds.

## Test/Build Signals
Build with `CONFIG_I2C_ASPEED`, with and without `CONFIG_I2C_SLAVE`. Runtime signals include `i2c bus N registered, irq M`, successful master read/write and SMBus block transfers, slave read/write callbacks, multi-master pending behavior, bus recovery, reset on timeout, and compatible-specific clock divider programming.
