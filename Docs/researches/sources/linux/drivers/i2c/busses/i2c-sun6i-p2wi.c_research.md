# Research: sources/linux/drivers/i2c/busses/i2c-sun6i-p2wi.c

## Purpose
This file implements the Allwinner sun6i P2WI controller. P2WI is a push-pull two-wire PMIC bus that resembles SMBus byte-data access but is not standard SMBus: it supports one target, omits normal addressing and ACK bits, adds parity, and is primarily for AXP221-like PMIC access.

## Important APIs and Data Structures
`struct p2wi` stores the I2C adapter, transfer completion, last interrupt status, MMIO registers, clock, reset control, and optional fixed target address. The algorithm `p2wi_algo` exposes `.smbus_xfer = p2wi_smbus_xfer` and functionality `I2C_FUNC_SMBUS_BYTE_DATA`.

Important registers include control, clock control, interrupt enable/status, data address, data length, data registers, line control, and PMU mode control. Transfers use `P2WI_DADDR0`, `P2WI_DATA0`, `P2WI_DLEN`, `P2WI_INTE`, and `P2WI_CTRL`.

## Control Flow
Probe reads `clock-frequency`, validates it is nonzero and <= 6 MHz, enforces at most one child node, records that child `reg` as the only allowed target address when present, maps registers, gets IRQ/clock/reset, deasserts reset, initializes the adapter, requests the IRQ, soft-resets the controller, computes and clamps the clock divider, programs the clock control register, and registers the adapter.

`p2wi_smbus_xfer` validates the target address and data pointer, writes the command/register address, writes data for writes, sets transfer length and read/write bit, checks the START bit is idle, enables interrupts, starts the transfer, waits for completion, maps load-busy and transfer-error status to errors, and returns read data from `P2WI_DATA0` for reads. The IRQ captures and clears status bits then completes the waiter.

## Dependencies
The driver depends on platform/OF, MMIO, IRQ, clocks, reset controls, completions, and the Linux I2C SMBus adapter interface. It matches `allwinner,sun6i-a31-p2wi`.

## Integration Points
The driver registers as an I2C adapter, but only SMBus byte-data operations are implemented. Device-tree children constrain the allowed PMIC address; absence of children allows userspace `i2c-dev` access without address filtering. Remove asserts reset and unregisters the adapter.

## Risks
`wait_for_completion` has no explicit timeout, so a lost interrupt can hang a transfer. The bus is intentionally incompatible with normal SMBus devices despite using the I2C adapter interface. Only one target is supported and enforced at runtime. Clock divider clamping may produce a different bus rate than requested. Error reporting is coarse: transfer error maps to `-ENXIO` without exposing the hardware error ID.

## Test and Build Signals
Build requires Allwinner platform support, reset, clocks, and I2C core. Runtime tests should include valid and invalid target addresses, byte-data read/write to the PMIC, clock-frequency boundary values, interrupt completion, reset assertion on remove, and probe with zero, one, and too many child nodes.
