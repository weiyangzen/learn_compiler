# Research: sources/linux/drivers/i2c/busses/i2c-viai2c-zhaoxin.c

## Purpose
`i2c-viai2c-zhaoxin.c` supports Shanghai Zhaoxin IIC controllers using the VIAI2C common byte-mode engine plus Zhaoxin-specific FIFO mode, ACPI discovery, bus-speed programming, and resume restore.

## Important APIs/Data Structures
`struct viai2c_zhaoxin` stores hardware revision, timing register value, MCR value, and current FIFO transfer length. `zxi2c_algorithm` uses `zxi2c_xfer()`, and quirks disallow zero-length transfers while allowing combined write-then-read.

## Control Flow
Probe initializes common state, requests a shared IRQ, allocates private state, selects bus speed from ACPI using a golden timing table, sets timing registers, reads hardware revision, fills adapter metadata with ACPI companion, and registers via `devm_i2c_add_adapter()`. `zxi2c_xfer()` waits for bus ready, chooses FIFO mode for suitable single messages, otherwise byte mode, enables matching interrupts, starts transfer, waits for completion, and disables interrupts.

## Dependencies
The driver depends on ACPI matching (`IIC1D17`), VIAI2C common helpers, platform resources, shared IRQ handling, and ACPI bus speed helpers.

## Integration Points
FIFO-mode helpers operate on Zhaoxin registers while byte mode delegates to `viai2c_xfer()` and `viai2c_irq_xfer()`. Resume resets the controller and reapplies saved bus speed.

## Risks
FIFO mode selection depends on message length, revision, and single-message semantics; combined transfers fall back to byte mode. Timing sanity accepts firmware FSTP only if close to golden values. A timeout in byte mode writes CR end bits to recover, so register semantics must match hardware.

## Test/Build Signals
Runtime signals include speed-mode info logs, warnings about discarded firmware timing, NACK errors, FIFO completion interrupts, byte-mode timeouts, and correct behavior after system resume.
