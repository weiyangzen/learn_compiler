# Research: sources/linux/drivers/i2c/busses/i2c-emev2.c

## Purpose
This file implements the Renesas EMEV2 IIC controller driver with both master transfers and I2C slave support. It uses interrupt completions for master byte transfers and dispatches addressed slave events to the Linux I2C slave framework.

## Important APIs/Data Structures
`struct em_i2c_device` holds MMIO base, adapter, completion, optional slave client, and IRQ. Register macros cover control, status, slave address, clock, and flag registers. `em_i2c_algo` provides `.xfer`, `.functionality`, `.reg_slave`, and `.unreg_slave`, advertising `I2C_FUNC_SLAVE`.

## Control Flow
`em_i2c_probe()` maps registers, enables the `sclk` clock, fills adapter fields, initializes completion, resets the controller, requests IRQ, and registers the adapter. `em_i2c_xfer()` rejects a busy bus, then calls `__em_i2c_xfer()` for each message. The message path issues START, sends address, waits for completion/status, handles NACK, configures read interrupt mode when needed, loops over bytes, sends STOP on the final message, and resets after timeout/arbitration errors. `em_i2c_irq_handler()` first gives slave mode a chance to handle the interrupt; otherwise it completes the master wait.

## Dependencies
The file depends on platform resources, OF matching `renesas,iic-emev2`, clock framework, IRQs, completions, and Linux I2C slave APIs.

## Integration Points
The adapter is registered as `"EMEV2 I2C"` with OF child discovery. Slave registration writes the 7-bit slave address to `I2C_OFS_SVA0`, and unregister clears it then synchronizes IRQ before dropping the slave pointer.

## Risks
Master and slave interrupts share the same IRQ path; stop detection can be ambiguous and may be returned to the master path if not handled as a slave event. Ten-bit slave addresses are not supported. Reset paths use bounded busy loops with `WARN_ON` rather than sleeping. Busy bus returns `-EAGAIN`.

## Test/Build Signals
Build requires platform/OF I2C and slave support for full coverage. Runtime tests should cover master read/write, repeated messages, NACK/arbitration loss, timeout reset, slave write/read/stop events, unregister synchronization, and clock-enabled probe.
