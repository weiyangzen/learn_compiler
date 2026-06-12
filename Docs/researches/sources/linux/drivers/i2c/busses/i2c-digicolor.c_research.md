# Research: sources/linux/drivers/i2c/busses/i2c-digicolor.c

## Purpose
This file implements an I2C adapter for Conexant Digicolor SoCs. It drives a byte-command controller with explicit START, RESTART, ACK/NACK, read, write, and STOP commands, using an IRQ-driven state machine per I2C message.

## Important APIs/Data Structures
`struct dc_i2c` stores adapter, device, MMIO registers, clock, configured frequency, current message, buffer pointer, last-message flag, spinlock, completion, state, and error. The state enum covers idle, start, address, write, read, and stop. `dc_i2c_algorithm` exposes `.xfer = dc_i2c_xfer` and functionality including `I2C_FUNC_NOSTART`.

## Control Flow
`dc_i2c_probe()` reads `clock-frequency` or defaults to standard mode, allocates state, gets clock and MMIO resource, requests IRQ, fills adapter metadata, initializes hardware, enables the clock, and registers the adapter. `dc_i2c_xfer()` calls `dc_i2c_xfer_msg()` for each message. Per-message transfer initializes state under spinlock, enables controller IRQs, emits START/RESTART or NOSTART data/read commands, waits up to 100 ms for completion, disables IRQs, and returns error or success. `dc_i2c_irq()` clears the interrupt, checks command completion status, advances the state machine, reads/writes bytes, and completes on STOP or non-last-message boundary.

## Dependencies
The driver depends on platform device resources, OF matching, clock framework, completions, spinlocks, IRQ APIs, and Linux I2C core. It binds `cnxt,cx92755-i2c`.

## Integration Points
Adapter `algo_data` points to `struct dc_i2c`. The controller clock divisor is programmed in `II_CLOCKTIME` based on input clock and `clock-frequency`. OF node and parent device are attached to the adapter so child I2C devices can be discovered.

## Risks
The controller is byte-command oriented, so state-machine errors or missed interrupts can strand the transfer. Timeout handling simply sets state idle and returns `-ETIMEDOUT`. Ten-bit addressing is not implemented despite normal I2C support. Clock divisor range is one byte, so unsupported frequencies fail probe.

## Test/Build Signals
Build requires platform/OF I2C support and clock APIs. Runtime signals include successful clocktime programming, IRQ-driven reads/writes, repeated-start/NOSTART behavior, ACK-bad/abort mapping to `-EIO`, and clean clock disable on remove.
