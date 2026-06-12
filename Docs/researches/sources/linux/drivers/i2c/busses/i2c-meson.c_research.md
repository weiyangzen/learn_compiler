# Research: sources/linux/drivers/i2c/busses/i2c-meson.c

## Purpose

This platform driver supports Amlogic Meson I2C controllers. The hardware executes compact token lists, so the driver translates each I2C message into up to eight data tokens per hardware transaction and restarts token execution until a message is complete.

## Important APIs/Data Structures

`struct meson_i2c` stores adapter, device, MMIO base, clock, current message, state, last-message flag, byte count/position, error, spinlock, completion, two token-list words, token count, and SoC data. `struct meson_i2c_data` supplies the SoC-specific clock-divider function.

Token constants model START, slave address read/write, data, last data, STOP, and END. The algorithm exposes `.xfer`, `.xfer_atomic`, and functionality of I2C plus SMBus emulation.

## Control Flow

Probe parses firmware timing, allocates state, retrieves match data, gets and enables the clock, maps registers, requests IRQ, clears START, disables filters, programs clock dividers using Meson6 or GXBB/AXG timing logic, and registers the adapter.

`meson_i2c_xfer_messages()` processes messages sequentially. `meson_i2c_xfer_msg()` resets token state, configures ACK-ignore from `I2C_M_IGNORE_NAK`, optionally emits START/address tokens, sets read/write state, prepares the first token list, and sets the START bit. In interrupt mode it waits for completion; in atomic mode it polls the control status bit. Completion logic checks the hardware error bit, copies read data from token read registers, advances position, either completes the message or prepares the next token batch and restarts hardware.

## Dependencies

The driver depends on platform devices, OF match data, clocks, IRQs, completions, spinlocks, MMIO, polling helpers, bitfield helpers, and the I2C core timing parser.

## Integration Points

OF compatibles are `"amlogic,meson6-i2c"`, `"amlogic,meson-gxbb-i2c"`, and `"amlogic,meson-axg-i2c"`. Child devices attach through the adapter's OF node. The driver relies on SoC match data for correct divider calculation.

## Risks

Each hardware token batch handles at most eight bytes, so position/count handling must be exact across interrupts. The hardware automatically generates STOP on NAK when ACK-ignore is not set; the driver maps this to `-ENXIO`. Atomic mode manually calls transfer completion after polling and must avoid races with IRQ-triggered late completion. Clock-divider math clamps too-low requested frequencies and disables filtering in probe.

## Test/Build Signals

Build signals include successful compilation with OF match data and clock APIs. Runtime signals include adapter registration as `"Meson I2C adapter"`, IRQ completions for multi-token transfers, successful atomic transfers, no 500 ms timeout, and no persistent `REG_CTRL_ERROR`/`-ENXIO` reports for expected devices.
