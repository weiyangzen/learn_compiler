# Research: sources/linux/drivers/i2c/busses/i2c-ibm_iic.c

## Purpose

`i2c-ibm_iic.c` drives the IBM PPC 4xx on-chip IIC peripheral. It supports normal I2C transfers, SMBus emulation, 10-bit addressing, optional interrupt or polling completion, fast or standard timing, and a special bit-banged SMBus quick path because the controller does not support zero-length transactions directly.

## Important APIs and Data Structures

- `struct ibm_iic_private` is defined in `i2c-ibm_iic.h` and holds the adapter, register pointer, waitqueue, IRQ, speed mode, and clock divider.
- `iic_algo` exposes `.xfer = iic_xfer` and `.functionality = iic_func`.
- `timings[]` provides standard and fast-mode nanosecond values for direct-control bit-banged SMBus quick.
- Module parameters `iic_force_poll` and `iic_force_fast` override interrupt and speed policy.
- `iic_dev_init()`, `iic_dev_reset()`, `iic_wait_for_tc()`, and `iic_xfer_bytes()` are the core controller lifecycle and transfer helpers.

## Control Flow

Probe maps the OF resource, initializes a waitqueue, requests an IRQ unless polling is forced or unavailable, reads fast-mode and clock-frequency properties, computes the clock divider, initializes registers, fills the adapter, and registers it. Generic transfers validate all messages for address compatibility and positive length. A single zero-length message is treated as SMBus quick and bit-banged through `directcntl`. For normal transfers, the driver verifies the bus is free, flushes the controller buffer, programs the remote target address, then transfers in chunks of up to four bytes, using repeated-start control for combined messages.

Completion is interrupt-driven through `iic_handler()` waking a waitqueue, or polling-driven by repeatedly checking the pending-transfer bit. Errors clear extended status, flush buffers, and may soft-reset the controller when the bus is stuck. Timeout or signal interruption aborts the active transfer.

## Dependencies

Kconfig exposes `CONFIG_I2C_IBM_IIC`, dependent on PowerPC 4xx. The source uses OF address and IRQ APIs, platform devices, MMIO byte accessors, waitqueues, Linux I2C core APIs, and the local header `i2c-ibm_iic.h`.

## Integration Points

The OF compatible is `"ibm,iic"`. The adapter is named `"IBM IIC"` and marked `I2C_CLASS_HWMON`. Board clock data can come from the controller node or parent node, and speed can be selected through a `fast-mode` property or module parameter.

## Risks

All messages in a transfer must target the same address and address mode; mixed-address transactions are rejected. SMBus quick relies on direct-control bit banging and only supports 7-bit addressing. Polling mode can be interrupted by signals, returning `-ERESTARTSYS`. Recovery toggles SCL up to a fixed count and then reinitializes; persistent stuck-bus failures become remote I/O errors. The legacy code uses manual allocation and cleanup.

## Test and Build Signals

Build with `CONFIG_I2C_IBM_IIC` on 4xx. Runtime signals include OF probe, clock-frequency parsing, interrupt and forced-poll modes, standard and fast mode, normal read/write transfers, combined repeated-start transfers to the same address, 10-bit address transfers, SMBus quick emulation, and recovery after NACK, arbitration loss, timeout, or stuck bus.
