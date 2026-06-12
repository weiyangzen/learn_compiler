# Research: sources/linux/drivers/i2c/busses/i2c-hisi.c

## Purpose

`i2c-hisi.c` drives the HiSilicon Kunpeng/Ascend I2C controller. It is an interrupt-driven master controller driver with configurable standard, fast, and high-speed timing derived from firmware I2C timings and the controller input clock.

## Important APIs and Data Structures

- `struct hisi_i2c_controller` owns the adapter, MMIO base, clock, IRQ, transfer completion pointer, message indexes, RX/TX buffer indexes, target address, transfer error flags, firmware timings, clock rate, and spike-filter length.
- `hisi_i2c_algo` exposes `.xfer = hisi_i2c_xfer` and supports I2C, 10-bit addressing, and SMBus emulation.
- Register helpers enable, disable, and clear main and TX-empty interrupts.
- FIFO constants define 64-byte TX/RX FIFOs and threshold programming.

## Control Flow

Probe maps registers, obtains the IRQ, disables interrupts, requests the handler, gets an optional clock or falls back to the `"clk_rate"` firmware property, computes kHz rate, configures bus timing, fills the adapter, and registers it with devm-managed I2C add.

Transfer setup resets software indexes, stores the message array, points `completion` at a stack completion, programs address width and target address from the first message, clears both FIFOs, clears stale interrupts, and enables all interrupts. The IRQ handler ignores events when no transfer completion is active, feeds TX commands when TX-empty fires, drains RX FIFO on RX-full or transfer completion, records FIFO/transfer errors, and completes only on `HISI_I2C_INT_TRANS_CPLT`. The command FIFO uses `RW`, repeated-start, and stop bits to encode reads, writes, and multi-message transfers.

## Dependencies

Kconfig exposes `CONFIG_I2C_HISI`, dependent on `ARM64` or `COMPILE_TEST`. The driver uses platform devices, OF compatible `"hisilicon,ascend910-i2c"`, ACPI ID `"HISI03D1"`, clock framework, firmware property APIs, bitfield helpers, completions, and IRQs.

## Integration Points

It registers a normal I2C adapter named with the device name, uses `i2c_parse_fw_timings()` to honor firmware bus timing, and supports both ACPI and device tree enumeration. It uses `devm_i2c_add_adapter()` so adapter cleanup follows device lifetime.

## Risks

The controller target address is programmed from the first message only; mixed-address message arrays are not explicitly rejected. Timeout recovery disables interrupts, synchronizes the IRQ, and calls generic bus recovery, but no dedicated bus recovery info is provided in this file. Timing math subtracts spike, edge, and fixed cycle counts; unusual firmware timing values or low clock rates could underflow unsigned calculations. Error reporting collapses transfer and FIFO errors to `-EIO`.

## Test and Build Signals

Build with `CONFIG_I2C_HISI` and either OF or ACPI match data. Runtime signals include successful clock-rate acquisition, expected speed-mode log, IRQ-driven completion, 10-bit address transfers, repeated-start message arrays, RX FIFO draining, and timeout path behavior. Useful failure tests include FIFO read/write errors, transfer error interrupts, missing clock or `clk_rate` property, and unsupported or extreme timing values.
