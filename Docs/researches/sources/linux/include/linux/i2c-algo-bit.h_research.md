# Research: sources/linux/include/linux/i2c-algo-bit.h

## Purpose
This header defines the bit-banging I2C adapter algorithm interface. It lets hardware-specific drivers provide GPIO or register callbacks for SCL/SDA manipulation while the generic algorithm implements I2C transfers.

## Important APIs/Data Structures
`struct i2c_algo_bit_data` contains private callback data, `setsda`, `setscl`, `getsda`, `getscl`, optional `pre_xfer` and `post_xfer`, timing fields `udelay` and `timeout`, and `can_do_atomic` for non-sleeping callbacks. Registration APIs are `i2c_bit_add_bus()` and `i2c_bit_add_numbered_bus()`. `i2c_bit_algo` exposes the generic `struct i2c_algorithm`.

## Control Flow
A low-level adapter fills callback operations, attaches them through `i2c_adapter::algo_data`, and registers the adapter through the bit algorithm. During transfers, the algorithm toggles SCL/SDA with delays, samples line state for arbitration/ACK, and wraps the transfer with optional pre/post callbacks.

## Dependencies
It depends on `linux/i2c.h` for adapter and algorithm definitions. Timing values are in microseconds and jiffies.

## Integration Points
It integrates with GPIO-like I2C controllers, board-specific adapters, and the generic I2C core through `struct i2c_algorithm`.

## Risks
Callbacks that sleep must not advertise `can_do_atomic`. Timing outside I2C/SMBus bounds can break devices. Missing `getscl` or `getsda` support limits arbitration and clock-stretching handling. Incorrect pre/post hooks can leave pins in the wrong mode.

## Test/Build Signals
Build drivers using numbered and dynamic bus registration. Runtime signals include standard-mode and fast-mode transfers, clock stretching behavior, NACK handling, bus recovery interaction, and atomic transfer paths when enabled.
