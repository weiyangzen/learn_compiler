# Research: sources/linux/drivers/i2c/busses/i2c-cbus-gpio.c

## Purpose
This file implements a GPIO-bitbanged CBUS adapter exposed through the I2C SMBus interface for Nokia Internet Tablets. It supports only 16-bit SMBus word reads and writes over a three-wire CBUS-style protocol.

## Important APIs/Data Structures
- `struct cbus_host` stores the spinlock, device pointer, and GPIO descriptors for clock, data, and select.
- `cbus_i2c_algo` provides `.smbus_xfer`, `.smbus_xfer_atomic`, and `.functionality`.
- `CBUS_ADDR_BITS` and `CBUS_REG_BITS` define the protocol's 3-bit device address and 5-bit register address fields.

## Control Flow
Probe allocates an adapter and host, requires exactly three GPIOs, gets CLK/DAT/SEL descriptors, names them, initializes the adapter and spinlock, and registers a numbered adapter. SMBus transfers reject non-word-data requests, take the spinlock with IRQs disabled, assert SEL, bitbang device address, read/write flag, register address, then either write a 16-bit payload or switch DAT to input and receive a 16-bit word before deasserting SEL.

## Dependencies
The driver depends on GPIO descriptor APIs, spinlocks, platform devices, optional OF matching, and the I2C SMBus adapter API. It intentionally disables local interrupts during a transfer to preserve bit timing.

## Integration Points
It binds to platform/OF name `i2c-cbus-gpio`, registers a numbered adapter using `pdev->id`, and exposes only `I2C_FUNC_SMBUS_READ_WORD_DATA` and `I2C_FUNC_SMBUS_WRITE_WORD_DATA`.

## Risks
The implementation is protocol-specific and not a general I2C bitbang driver. Transfers run under a spinlock with interrupts disabled, so slow or sleeping GPIO providers would be unsafe. Error paths after changing DAT direction must leave SEL/CLK state sensible for the next transfer.

## Test/Build Signals
Test probe rejection with fewer/more than three GPIOs, word read/write operations, unsupported SMBus sizes returning `-EINVAL`, DAT direction switching failures, atomic SMBus path behavior, and numbered adapter registration/removal.
