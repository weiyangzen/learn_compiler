# Research: sources/linux/drivers/i2c/busses/i2c-k1.c

## Purpose

This driver supports the SpacemiT K1 SoC I2C controller. It provides both interrupt-driven normal transfers and polling-based atomic transfers through the I2C adapter algorithm.

## Important APIs/Data Structures

`struct spacemit_i2c_dev` stores device/adapter state, MMIO base, IRQ, requested clock frequency, active message array, current message index, buffer pointer, byte count, transfer state, PIO/interrupt mode flag, completion, and last status.

`enum spacemit_i2c_state` models IDLE, START, READ, and WRITE. The algorithm uses `.xfer = spacemit_i2c_xfer`, `.xfer_atomic = spacemit_i2c_pio_xfer_atomic`, and functionality returns I2C plus SMBus emulation without SMBus quick.

## Control Flow

Probe reads `clock-frequency`, clamps it to 100 kHz or 400 kHz because high-speed is unsupported, maps registers, obtains IRQ, requests the IRQ with `IRQF_NO_SUSPEND`, enables function and bus clocks, deasserts optional reset, resets hardware, initializes the adapter, and registers a numbered adapter.

Transfers call `spacemit_i2c_xfer_common()`, which selects PIO or interrupt mode, computes timeout from byte count and bus frequency, initializes controller interrupt/mode bits, enables the unit, waits for bus idle, and processes messages. `spacemit_i2c_start()` writes the 7-bit address plus direction and asserts START/TB. State handlers consume transmit-empty or receive-full events, advance buffers, and program ACK/NACK, STOP, and transfer-byte bits. Completion is signaled on master stop, error, or all bytes consumed. PIO mode repeatedly polls status and invokes the same state handlers.

## Dependencies

The driver depends on platform devices, OF properties, clocks, reset controls, MMIO access, interrupt handling, completions, polling helpers, and the I2C core.

## Integration Points

The OF compatible is `"spacemit,k1-i2c"`. Firmware must supply memory, IRQ, `"func"` and `"bus"` clocks, and may supply reset. The registered adapter uses `pdev->id` and `of_node` for numbering and child binding.

## Risks

The controller has explicit bus recovery paths for SDA/SCL stuck states and early bus busy, but recovery can still fail if SDA remains low after nine reset clocks. PIO mode emulates completion semantics and needs special write-last-byte handling. Error status maps arbitration loss to `-EAGAIN`, NACK to `-ENXIO`, and other errors to `-EIO`; incorrect status clearing could hide the real cause. The driver only supports 7-bit addresses and clamps unsupported frequencies.

## Test/Build Signals

Build signals include successful compile with reset and clock APIs. Runtime signals include adapter registration named `"spacemit-i2c-adapter"`, successful interrupt and PIO transfers, and no `"msg completion timeout"`, `"unit reset failed"`, or transfer-failed logs. Atomic I2C users should exercise `.xfer_atomic` to verify polling mode.
