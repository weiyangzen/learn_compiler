# Research: sources/linux/drivers/i2c/busses/i2c-microchip-corei2c.c

## Purpose
This file implements the platform I2C adapter driver for Microchip CoreI2C hardware, covering PolarFire SoC hard peripherals and FPGA soft-core instances. It exposes standard I2C transfers plus a driver-local SMBus emulation path through the Linux I2C adapter API.

## Important APIs/Data Structures
- `struct mchp_corei2c_dev` stores MMIO base, clock, adapter, completion, current message queue, buffer pointer, message counters, transfer error, bus clock rate, cached ISR status, and repeated-start state.
- Register and bit macros describe `CORE_I2C_CTRL`, `CORE_I2C_STATUS`, `CORE_I2C_DATA`, SMBus registers, control bits such as `CTRL_STA`, `CTRL_STO`, `CTRL_SI`, `CTRL_AA`, and many I2C controller status codes.
- `mchp_corei2c_xfer()` is the `.xfer` implementation and hands byte-level progress to the interrupt state machine.
- `mchp_corei2c_smbus_xfer()` maps a limited set of SMBus operations onto one or two I2C messages.
- `mchp_corei2c_algo` advertises `.xfer`, `.smbus_xfer`, and `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.

## Control Flow
Probe maps registers, gets the IRQ and input clock, reads `clock-frequency` with a 100 kHz default, rejects rates above 400 kHz, installs a shared IRQ handler, enables the clock, initializes the divisor, and registers an `i2c_adapter`. The clock divisor is selected from the controller's discrete control-bit combinations and verified by reading back the control register.

An I2C transfer enables the core, initializes queue state, primes the first message fields, sets `CTRL_STA`, and waits on `msg_complete`. The ISR checks `CTRL_SI`, reads the status register, dispatches `mchp_corei2c_handle_isr()`, then clears `CTRL_SI`. The ISR state machine writes the address after START, transmits or receives bytes, controls ACK/NACK for final reads, emits STOP on final bytes, advances queued messages, and completes the transfer on success or error.

SMBus transfer support builds local `struct i2c_msg` arrays and stack buffers for byte, byte-data, word-data, and block-data transactions. Read forms that need a command byte use write-then-read with a repeated start; returned word and block data are copied back into `union i2c_smbus_data`.

## Dependencies
- Linux platform device, MMIO, IRQ, completion, clock, property, and I2C adapter APIs.
- Device tree matching for `microchip,mpfs-i2c` and `microchip,corei2c-rtl-v7`.
- Hardware support for the CoreI2C status-state machine and its discrete clock-divider encodings.

## Integration Points
- Registers with the I2C core via `i2c_add_adapter()` and stores driver data with `i2c_set_adapdata()`.
- Uses the platform IRQ as the byte-level transfer engine; transfer callers block on a completion.
- Device firmware supplies the MMIO resource, IRQ, input clock, optional `clock-frequency`, and OF node for child device discovery.
- Removal disables the input clock and deletes the adapter.

## Risks
- `mchp_corei2c_fill_tx()` decrements `msg_len` even when the length is already zero; current control flow only calls it with positive length, so that assumption must remain true.
- Repeated-start handling is keyed only on the next message being a read; unusual multi-message write chains may not match all controller/user expectations.
- SMBus Quick returns success without issuing a bus transaction, so functionality advertising relies on emulation rather than full hardware-backed coverage.
- Timeout paths return `-ETIMEDOUT` without explicitly resetting the controller in `mchp_corei2c_xfer()`, leaving recovery to later initialization or hardware state.
- Shared IRQ support means spurious SI handling must continue to return `IRQ_NONE` when no active buffer exists.

## Test/Build Signals
- Builds as a GPL platform driver named `microchip-corei2c`.
- Probe diagnostics cover missing clocks, invalid `clock-frequency`, IRQ request failure, clock enable failure, divider programming failure, and adapter registration failure.
- Runtime error signals are standard I2C errno values: `-EAGAIN` for arbitration loss, `-ENXIO` for NACK, and `-ETIMEDOUT` for completion timeout.
- Functional testing should exercise plain reads/writes, write-then-read repeated starts, SMBus word/block data, invalid clock rates, and interrupt timeout/error paths.
