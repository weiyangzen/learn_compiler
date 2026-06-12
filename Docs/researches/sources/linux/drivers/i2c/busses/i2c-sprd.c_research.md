# Research: sources/linux/drivers/i2c/busses/i2c-sprd.c

## Purpose
This file implements the Spreadtrum/Unisoc SC9860 I2C controller driver as a Linux platform I2C adapter. It exposes normal I2C and SMBus-emulated transfers through the I2C core, programs controller dividers for 100 kHz or 400 kHz operation, and uses FIFO threshold interrupts plus runtime PM to move messages through the hardware.

## Important APIs and Data Structures
The main state container is `struct sprd_i2c`, which embeds `struct i2c_adapter`, the MMIO base, IRQ, clocks, completion, current `struct i2c_msg`, active buffer pointer, byte count, bus/source clock rates, and an error field consumed after interrupt completion. Register helpers cover count, target address, START/STOP behavior, ACK/IRQ clearing, FIFO reset, byte read/write, FIFO threshold programming, and transfer mode selection.

The adapter algorithm is `sprd_i2c_algo`, with `.xfer = sprd_i2c_xfer` and `.functionality = sprd_i2c_func`. Probe and PM integration use `devm_platform_ioremap_resource`, `platform_get_irq`, `devm_request_threaded_irq`, `i2c_add_numbered_adapter`, `pm_runtime_*`, and clock APIs.

## Control Flow
`sprd_i2c_probe` allocates the device, maps registers, gets the IRQ, initializes the adapter, reads optional `clock-frequency`, verifies only standard/fast speeds are used, initializes clocks, enables hardware, turns on runtime autosuspend, requests a threaded interrupt, and registers the numbered adapter.

For transfers, `sprd_i2c_xfer` resumes the device and calls `sprd_i2c_handle_msg` for each message. `sprd_i2c_handle_msg` resets the FIFO, writes address/count, selects read or write mode, controls whether the controller emits STOP, primes write data or enables read FIFO-full interrupts, starts the transfer, and waits up to `I2C_XFER_TIMEOUT`. The hard IRQ clears terminal START/IRQ state and disables FIFO interrupts, then wakes the threaded IRQ. The thread continues FIFO service when more data remains and ACK is good, otherwise sets `err`, reads any short final receive tail, clears ACK/START, and completes the waiter.

## Dependencies
The driver depends on Linux I2C core, platform device/OF matching, MMIO accessors, completions, threaded interrupts, runtime PM, and three clocks named `i2c`, `source`, and `enable`. The compatible string is `sprd,sc9860-i2c`. Runtime suspend disables the enable clock; runtime resume enables it and reprograms controller state.

## Integration Points
The file integrates with device tree aliases for numbered adapters, the I2C core as `sprd-i2c`, and system sleep through noirq suspend/resume that marks the adapter suspended/resumed around forced runtime PM transitions. It advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.

## Risks
Clock handling is fragile: if parent clock lookup or parent selection fails, fallback source-rate behavior is non-obvious and divider calculations assume valid `src_clk`. Transfer correctness depends on FIFO thresholds matching hardware behavior; reads use a full threshold of 15 while the named FIFO depth is 12, so this code is tightly coupled to controller-specific interrupt semantics. Timeout paths return without an explicit controller reset in `sprd_i2c_handle_msg`, relying on later PM/hardware state recovery. Only 100 kHz and 400 kHz are accepted, so unsupported DT frequencies fail probe.

## Test and Build Signals
Build coverage requires the platform driver and PM/OF/I2C dependencies enabled. Runtime signals include successful probe log through adapter registration, working standard and fast transfers, repeated-start sequences across multi-message transfers, ACK/NACK error propagation as `-EIO`, timeout behavior as `-ETIMEDOUT`, and suspend/runtime-autosuspend cycles that reinitialize the controller on resume.
