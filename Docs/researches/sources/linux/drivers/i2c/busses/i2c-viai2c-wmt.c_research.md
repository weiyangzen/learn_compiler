# Research: sources/linux/drivers/i2c/busses/i2c-viai2c-wmt.c

## Purpose
`i2c-viai2c-wmt.c` is the Wondermedia platform wrapper around the VIAI2C common byte-mode engine. It configures clocking, timing, interrupts, and adapter registration for `wm,wm8505-i2c`.

## Important APIs/Data Structures
The driver reuses `struct viai2c`. `wmt_i2c_algo` points `.xfer` at `viai2c_xfer()` and advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL | I2C_FUNC_NOSTART`. WMT-specific timing macros include `TR_STD`, `TR_HS`, `SCL_TIMEOUT()`, and MCR clock constants.

## Control Flow
Probe calls `viai2c_init()`, gets the IRQ, requests `wmt_i2c_isr()`, obtains the clock, reads `clock-frequency`, fills adapter fields, resets hardware, and calls `i2c_add_adapter()`. Reset enables and sets the clock to 20 MHz, clears/arms interrupts, enables the controller, read-clears CSR, and programs timing. The ISR clears status, maps address NACK/SCL timeout to errors, calls `viai2c_irq_xfer()`, and completes on done/error.

## Dependencies
It depends on the clock framework, OF resources, platform IRQs, and the common VIAI2C module.

## Integration Points
The adapter's OF node is inherited from the platform device, enabling child device enumeration. Removal disables interrupts, disables the clock, and unregisters the adapter.

## Risks
Clock acquisition uses `of_clk_get()` and manual disable rather than devm clock cleanup. If `i2c_add_adapter()` fails, the reset-enabled clock is explicitly disabled; other later failures must not leak it. WMT-specific `I2C_M_NOSTART` handling is split between common and wrapper code.

## Test/Build Signals
Probe diagnostics include clock request, clock enable/rate failures, IRQ request failures, and adapter registration failure. Runtime tests should cover standard and fast timing, `I2C_M_NOSTART`, NACK, and SCL timeout handling.
