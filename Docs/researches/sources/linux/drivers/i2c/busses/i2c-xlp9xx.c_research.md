# Research: sources/linux/drivers/i2c/busses/i2c-xlp9xx.c

## Purpose
This file implements the Broadcom/Cavium XLP9xx/XLP5xx I2C controller. It uses MMIO FIFOs and interrupts to provide I2C master transfers, 10-bit address support, SMBus block-read length handling, and optional SMBus alert registration.

## Important APIs and Data Structures
`struct xlp9xx_i2c_dev` holds the adapter, completion, SMBus alert setup, optional ARA client, IRQs, FIFO transfer state, clock rates, error bits, and MMIO base. `xlp9xx_i2c_algo` provides `.xfer`. Register helpers wrap `readl()`/`writel()` for controller registers. Functionality reports SMBus emulation, SMBus block read, generic I2C, and 10-bit addressing.

## Control Flow
Probe maps MMIO, gets the main IRQ and optional alert IRQ, selects input and bus frequencies, initializes the controller, requests the IRQ, initializes adapter fields, registers the adapter, and optionally creates an SMBus alert device. `xlp9xx_i2c_xfer()` checks and recovers bus busy state, then sends each message through `xlp9xx_i2c_xfer_msg()`. Each message resets FIFO, programs address, direction, length, thresholds, interrupt masks, and command bits, then waits for completion. The ISR clears interrupt status, records error bits, fills TX FIFO, drains RX FIFO, handles dynamic block length, and completes on data-done or error.

## Dependencies
The driver depends on platform resources, ACPI IDs, optional clocks, MMIO, IRQs, completions, I2C core, and `i2c_new_smbus_alert_device()`.

## Integration Points
It binds to ACPI IDs `BRCM9007` and `CAV9007` with platform driver name `xlp9xx-i2c`. Adapter ACPI companion and OF node are copied from the platform device, enabling child enumeration.

## Risks
Clock divider calculation assumes valid `ip_clk_hz` and `clk_hz` values. Block read length correction depends on timely FIFO threshold interrupts and rejects invalid received lengths with `-EPROTO`. On timeout the controller is reinitialized, which may affect in-flight bus state. Optional SMBus alert setup silently degrades to debug logging when no alert IRQ is available.

## Test and Build Signals
Build requires I2C SMBus, platform, ACPI, clock, and interrupt support. Runtime tests should cover normal read/write, 10-bit addressing, SMBus quick, receive-length block reads with and without PEC, FIFO refill/drain boundaries, NACK/bus error/arbitration loss, timeout recovery, and SMBus alert IRQ setup.
