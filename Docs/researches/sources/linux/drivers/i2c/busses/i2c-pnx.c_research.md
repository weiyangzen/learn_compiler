# Research: sources/linux/drivers/i2c/busses/i2c-pnx.c

## Purpose

This file implements the I2C master adapter for Philips/NXP PNX010x/PNX4008 IP3204-based controllers. It drives a memory-mapped FIFO controller using interrupts, completions, and clock-derived SCL divider programming.

## Important APIs and Data Structures

`struct i2c_pnx_mif` is the per-transfer state: return code, read/write mode, completion, data buffer, remaining length, and the receive-order count used to issue dummy TX bytes for reads. `struct i2c_pnx_algo_data` owns the MMIO base, transfer state, clock, adapter, IRQ, timeout, and "last message" flag.

Register macros describe RX/TX FIFOs, status/control registers, clock low/high dividers, and FIFO level counters. `pnx_algorithm` provides `.xfer = i2c_pnx_xfer` and reports `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.

## Control Flow

Probe allocates adapter data, maps resource 0, obtains and enables the controller clock, reads optional OF `clock-frequency`, programs equal high/low clock dividers, resets the controller, requests the IRQ, and registers a numbered adapter. Suspend disables the clock and resume reenables it.

`i2c_pnx_xfer()` resets the bus if active or FIFOs are dirty, then iterates each message. For each message it initializes the transfer state, enables arbitration/NACK/data-request interrupts, writes a START plus slave address, and waits for completion. The interrupt handler checks arbitration and NACK errors, then calls either `i2c_pnx_master_xmit()` or `i2c_pnx_master_rcv()` depending on mode. Receive transfers generate dummy TX writes to clock bytes into the RX FIFO, and the last receive byte programs STOP/NAK behavior.

Timeout handling resets the master, disables interrupts, and returns `-EIO`. After each message and at the end of the batch the driver clears status bits and rechecks/reset-cleans the bus.

## Dependencies

The driver depends on the platform bus, OF optional matching, clocks, IRQs, MMIO, completions, and the I2C core. It registers through `subsys_initcall()` so the adapter is available before later subsystems such as USB.

## Integration Points

The OF compatible is `nxp,pnx-i2c`; the platform name is `pnx-i2c`. Resource 0 is the controller MMIO area and IRQ 0 is mandatory. The adapter OF node is retained for child-device discovery when present.

## Risks

Only 7-bit addresses are supported. The transfer engine relies on interrupt progress and a fixed default 10 ms timeout, so slow buses or broken IRQ lines can cause resets. Reads depend on dummy writes and careful interrupt mask switching; off-by-one mistakes around `order` or `len` would corrupt transfer completion. `wait_timeout()` and reset waits use millisecond polling while the bus is active.

## Test and Build Signals

Build should cover platform, OF, clock, IRQ, and I2C core dependencies. Runtime signals include successful clock divider programming, controller reset completion, IRQ-driven read and write transfers, timeout recovery, and suspend/resume clock behavior. Functional tests should include zero-length writes, multi-message transfers, NACK handling, arbitration-loss handling, and bus-active cleanup.
