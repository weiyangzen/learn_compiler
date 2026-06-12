# Research: sources/linux/drivers/i2c/busses/i2c-imx.c

## Purpose

This driver implements the Freescale/NXP i.MX, Vybrid VF610, and S32G I2C adapter. It supports master transfers, atomic transfers, optional DMA acceleration, SMBus block reads, optional slave mode, bus recovery, clock-rate notifications, runtime PM, and system sleep integration.

## Important APIs/Data Structures

`struct imx_i2c_hwdata` captures SoC-specific register shift, divider table, interrupt-clear opcode, enable opcode, and errata flags. `struct imx_i2c_dma` stores TX/RX DMA channels, active channel, completion, DMA buffer metadata, and directions. `struct imx_i2c_struct` is the central adapter state: adapter, clock/notifier, MMIO base, wait queue, cached status, clock/divider fields, recovery info, DMA pointer, optional slave client, current message state, multi-master flag, slave lock, and slave timeout hrtimer.

The algorithm exposes `.xfer`, `.xfer_atomic`, `.functionality`, `.reg_slave`, and `.unreg_slave`. Functionality includes I2C, SMBus emulation, and SMBus read block data.

## Control Flow

Probe obtains IRQ and MMIO resource, allocates state, selects OF/ACPI/platform hwdata, enables runtime PM, requests a shared no-suspend IRQ, configures multi-master behavior, reads `clock-frequency`, registers a clock notifier, computes the IFDR divider, resets registers, optionally installs bus recovery pinctrl info, optionally requests DMA channels, and registers a numbered adapter.

Master transfers resume the device, call `i2c_imx_xfer_common()`, and autosuspend afterward. Common transfer start programs the divider, clears status, enables the controller, asserts master mode, waits for bus busy, and enables transmit/interrupt mode unless atomic polling is used. Each message may issue repeated START. Small or non-DMA-safe transfers use an ISR-driven state machine for write/read/read-block-data; atomic transfers poll status; DMA transfers offload most bytes but still handle address and final byte(s) with the CPU to satisfy hardware sequencing. All paths stop the bus, disable the controller, and reinitialize slave mode if a slave client is registered.

The IRQ handler first handles slave events under `slave_lock` when not in master mode, otherwise dispatches to the master state machine and wakes waiters.

## Dependencies

The driver depends on platform/OF/ACPI matching, clocks and clock notifiers, DMAengine, PM runtime, pinctrl-based bus recovery, IRQs, wait queues, hrtimers, spinlocks, and Linux I2C master/slave APIs.

## Integration Points

OF compatibles cover i.MX1/i.MX21/i.MX6/i.MX7/i.MX8, VF610, and S32G2; ACPI ID `"NXP0001"` maps to VF610 hwdata. Platform IDs support `"imx1-i2c"` and `"imx21-i2c"`. Device tree may provide `clock-frequency`, `single-master`, DMA channels, and pinctrl recovery states.

## Risks

The file handles several hardware variants with opposite interrupt-clear and enable semantics, so hwdata selection is critical. DMA paths require `I2C_M_DMA_SAFE` and avoid SMBus block reads. Last-byte read and STOP ordering is delicate; the driver intentionally stops before reading the final byte to avoid extra clock cycles. Slave mode uses an hrtimer to infer missing stop conditions. Runtime/system PM is complex because some clients need the controller alive during noirq phases. Errata ERR007805 limits some i.MX6-family buses below requested 400 kHz.

## Test/Build Signals

Build signals include successful compilation with DMAengine, PM, pinctrl, ACPI, and I2C slave APIs enabled as configured. Runtime signals include `"IMX I2C adapter registered"`, correct clock divider logs under debug, optional DMA channel log, successful regular and atomic transfers, slave event delivery if used, bus recovery on startup failure, and clean suspend/resume without timeout, arbitration-loss, or unexpected extra-clock read failures.
