# Research: sources/linux/drivers/i2c/busses/i2c-lpc2k.c

## Purpose

This platform driver implements an I2C master adapter for NXP LPC2xxx/LPC178x-style controllers. The hardware exposes a classic interrupt-driven I2C state machine with documented status codes.

## Important APIs/Data Structures

`struct lpc2k_i2c` stores the MMIO base, clock, IRQ, wait queue, adapter, current message, byte index, message status, and final-message flag. The status-code enum names controller-mode states such as START, repeated START, address ACK/NACK, data ACK/NACK, arbitration lost, read ACK/NACK, and idle.

The algorithm uses `.xfer = i2c_lpc2k_xfer` and advertises I2C plus SMBus emulation. Power management disables/enables the input clock in noirq suspend/resume.

## Control Flow

Probe maps registers, gets IRQ and clock, requests the interrupt, disables it initially, resets the controller, reads `clock-frequency` or defaults to standard mode, programs SCL high/low registers based on duty-cycle constants, and registers the adapter.

Transfer first requires the controller status to be idle; otherwise it tries to send STOP and wait for idle, resetting the adapter on timeout. Each message is processed independently. The first message starts with `STA`; later messages either continue without START for `I2C_M_NOSTART` or issue a repeated START. IRQs are enabled for the active message, and the caller waits up to one second for `msg_status` to change from `-EBUSY`.

The IRQ handler checks the SI bit and calls `i2c_lpc2k_pump_msg()`. That function interprets the hardware status code, writes address/data, reads received bytes, manages ACK/NACK before the final byte, sends STOP for the last message, disables IRQs when a message is done, and wakes the waiter on completion or error.

## Dependencies

The driver depends on platform/OF resources, clocks, IRQs, wait queues, MMIO access, scheduler timing, and the I2C core.

## Integration Points

The OF compatible is `"nxp,lpc1788-i2c"` and module alias is `"platform:lpc2k-i2c"`. Firmware supplies memory, IRQ, clock, and optionally `clock-frequency`. The adapter inherits the OF node for child device binding.

## Risks

The driver disables and re-enables IRQs around each message; incorrect sequencing can leave SI uncleared or IRQs disabled. `I2C_M_NOSTART` has special transmit-only handling and warns for zero-length messages. Timeout paths return `-ETIMEDOUT` and may need bus clear/reset. The read path treats `MR_DATA_R_NACK` as acceptable for final bytes, so address NACK is the key read failure check.

## Test/Build Signals

Build signals include successful compilation with clock and PM ops. Runtime signals include `"LPC2K I2C adapter"` probe log, adapter registration, interrupts with SI set, successful multi-message transfers, and no one-second wait timeouts, arbitration-lost `-EAGAIN`, NACK `-ENXIO`, or unexpected-status `-EIO` returns.
