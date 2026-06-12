# Research: sources/linux/drivers/i2c/busses/i2c-iop3xx.c

## Purpose

This driver implements an I2C master adapter for Intel XScale IOP3xx and IXP4xx I2C controllers. It exposes a standard `i2c_adapter` backed by byte-at-a-time MMIO transfers and interrupt-assisted wait queues.

## Important APIs/Data Structures

The adapter uses `struct i2c_algo_iop3xx_data` from `i2c-iop3xx.h` as `algo_data`. It tracks the controller base address, status bits observed by the IRQ handler, wait queue, spinlock, and optional GPIO descriptors for SCL/SDA output-data cleanup.

The external I2C API is `struct i2c_algorithm iop3xx_i2c_algo`, with `.xfer = iop3xx_i2c_xfer` and `.functionality = iop3xx_i2c_func`. Functionality advertises full I2C plus SMBus emulation. Probe/remove are platform-driver callbacks, and device matching is via `"intel,iop3xx-i2c"` and `"intel,ixp4xx-i2c"`.

## Control Flow

Probe allocates an `i2c_adapter` and private data, optionally obtains SCL/SDA GPIO descriptors, requests the MMIO region, maps it, obtains the IRQ, registers the interrupt handler, initializes wait/spin primitives, resets/enables the controller, and calls `i2c_add_numbered_adapter()`.

Transfers start with idle wait, controller reset, and enable. For each `i2c_msg`, the driver writes the 8-bit target address, asserts start and transfer-byte bits, waits for transmit completion, then loops through byte writes or reads. Reads set NACK and STOP on the last byte. Writes set STOP on the final byte. `iop3xx_i2c_wait_event()` sleeps on the IRQ-fed wait queue and checks timeout, bus error, and arbitration loss. Cleanup clears start/transfer/stop/SCL-enable bits after the message list.

The IRQ handler reads status, masks it to enabled status bits, clears handled status in hardware, accumulates received bits, and wakes waiters.

## Dependencies

The driver depends on the Linux I2C core, platform device resources, IRQ handling, MMIO helpers, wait queues, spinlocks, raw GPIO descriptor APIs, and the private header. It uses manual resource handling for the adapter/private data and memory region rather than fully devm-managed allocation.

## Integration Points

Integration with the kernel happens through `module_platform_driver()`, OF matching, and `i2c_add_numbered_adapter()`. Board or firmware data must provide a memory resource and IRQ. Optional GPIO descriptors named `"scl"` and `"sda"` are used only when the platform needs raw GPOD bits cleared before enabling the unit.

## Risks

The implementation is sensitive to hardware status timing and one-second wait timeouts. It intentionally refuses address `MYSAR` to avoid hardware latchup on self-addressing. Combined transactions are handled as repeated starts but the file comment states they are expected to target the same address. Resource cleanup is manual; failed probe paths and remove need to remain aligned. The IRQ path accumulates status under a spinlock, so missed or uncleared bits can cause hangs or spurious timeouts.

## Test/Build Signals

Build signals include successful compilation with `i2c-iop3xx.h` and platform driver registration. Runtime signals are a probed adapter named after the platform device, successful IRQ requests, and `i2cdetect`/client traffic completing without `-ETIMEDOUT`, `-EBUSY`, `-I2C_ERR_BERR`, or `-I2C_ERR_ALD`. Removal should release the memory region, unmap registers, and free adapter/private allocations.
