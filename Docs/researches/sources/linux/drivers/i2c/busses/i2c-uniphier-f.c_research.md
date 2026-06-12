# Research: sources/linux/drivers/i2c/busses/i2c-uniphier-f.c

## Purpose
`i2c-uniphier-f.c` drives the FIFO-enabled Socionext UniPhier FI2C controller. It supports normal I2C transfers using controller FIFOs, repeated starts, bus recovery, suspend/resume clock handling, and timing setup from the input clock.

## Important APIs/Data Structures
`struct uniphier_fi2c_priv` stores the adapter, MMIO base, clock, FIFO transfer state, interrupt mask, error code, flags, busy counter, and spinlock. Key flags include `UNIPHIER_FI2C_RD`, `UNIPHIER_FI2C_STOP`, `UNIPHIER_FI2C_MANUAL_NACK`, `UNIPHIER_FI2C_BYTE_WISE`, and `UNIPHIER_FI2C_DEFER_STOP_COMP`.

## Control Flow
Probe maps registers, reads `clock-frequency`, enables the clock, computes `clk_cycle`, initializes hardware timing, requests IRQ, and registers the adapter. Transfers first reject a persistently busy device, then iterate messages with `repeat` and `stop` state. `uniphier_fi2c_xfer_one()` resets FIFOs, initializes TX or RX, starts the controller, waits for completion, and handles deferred STOP completion for a read-address NAK hardware bug.

## Dependencies
The driver depends on platform resources, OF `socionext,uniphier-fi2c`, `clock-frequency`, Linux completions, `readl_poll_timeout()`, and `i2c_generic_scl_recovery`.

## Integration Points
It registers `uniphier_fi2c_algo` with `.xfer` and `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`. Recovery hooks read and drive SCL/SDA through bus monitor/reset registers. PM callbacks disable and re-enable the clock and reinitialize timing.

## Risks
IRQ state is sensitive: the controller pauses while status bits remain asserted, so missed clear/enable ordering can stall transfers. Long reads over 256 bytes require manual NACK handling. Deferred STOP polling uses a tight 20 us window and escalates to recovery on failure.

## Test/Build Signals
Useful signals include invalid `clock-frequency`, failed IRQ request, timeout paths, arbitration lost and no-ACK IRQs, and successful registration of `UniPhier FI2C`.
