# Research: sources/linux/drivers/i2c/busses/i2c-pxa.c

## Purpose

This file implements the Intel/Marvell PXA-family I2C adapter driver, including PXA2xx, PXA3xx, CE4100, PXA910, and Armada 3700 register layouts. It supports interrupt-driven master transfers, a polling/PIO mode, optional slave mode, high-speed mode setup, suspend/resume, and GPIO/pinctrl bus recovery.

## Important APIs and Data Structures

`struct pxa_reg_layout` maps logical registers to per-variant offsets and fast/high-speed control bits. `struct pxa_i2c` is the central state object: lock, wait queue, active message pointers, adapter, clock, optional slave client, debug logs, mapped registers, mode flags, high-speed parameters, busy mask, and `struct i2c_bus_recovery_info`.

The main algorithms are `i2c_pxa_algorithm` for IRQ mode and `i2c_pxa_pio_algorithm` for polling mode. Both report `I2C_FUNC_I2C`, `I2C_FUNC_SMBUS_EMUL`, `I2C_FUNC_PROTOCOL_MANGLING`, and `I2C_FUNC_NOSTART`; when `CONFIG_I2C_PXA_SLAVE` is enabled they also provide slave register/unregister callbacks.

## Control Flow

Probe selects the register layout from OF match data or platform ID/platform data, maps MMIO, gets the IRQ and clock, initializes optional bus recovery, assigns logical register pointers, configures speed/mode flags, enables the clock, selects IRQ or PIO algorithm, requests the IRQ when needed, resets or defers reset for Armada 3700 recovery, and registers a numbered adapter.

IRQ-mode transfers call `i2c_pxa_internal_xfer()`, which retries `I2C_RETRY` and `NO_SLAVE` outcomes up to `adap.retries`. `i2c_pxa_do_xfer()` waits for the bus to be free, enters master mode, optionally sends a high-speed master code, initializes active message state, starts the first address phase, then waits for the interrupt handler to drive the state machine and clear `msg_num`. TX-empty and RX-full handlers advance write/read buffers, repeated starts, `I2C_M_NOSTART`, `I2C_M_STOP`, STOP/NAK generation, and completion.

PIO mode uses the same IRQ handler as a polled state machine by calling it in a loop. Optional slave-mode handlers call `i2c_slave_event()` for read/write requests, received bytes, processed reads, and STOP events.

## Dependencies

The driver depends on platform devices, OF/device properties, clocks, MMIO, IRQs, pinctrl, GPIO descriptors, generic I2C bus recovery, optional platform data, and optional I2C slave support. CE4100 integration comes from `i2c-pxa-pci.c` creating `ce4100-i2c` platform devices.

## Integration Points

OF compatibles include `mrvl,pxa-i2c`, `mrvl,pwri2c`, `mrvl,mmp-twsi`, and `marvell,armada-3700-i2c`; platform IDs include `pxa2xx-i2c`, `pxa3xx-pwri2c`, `ce4100-i2c`, `pxa910-i2c`, and `armada-3700-i2c`. Recovery uses `scl` and `sda` GPIOs plus `default` and `recovery` pinctrl states. Platform data can request PIO, fast/high mode, class, master code, and clock rate.

## Risks

The transfer state machine is sensitive to interrupt ordering and hardware status bits; spurious arbitration-loss events are intentionally ignored in one path. Slave mode changes recovery assumptions and disables GPIO recovery. PIO mode depends on repeatedly invoking the IRQ handler and can spin for up to five seconds. Armada 3700 has a reset deferral workaround when recovery is present. Incorrect register layout selection will corrupt all register access.

## Test and Build Signals

Build coverage should include OF and non-OF platform-data paths, optional `CONFIG_I2C_PXA_SLAVE`, and CE4100 layout users. Runtime validation should cover read/write/repeated-start transfers, `I2C_M_NOSTART`, `I2C_M_STOP`, retry on NAK/no-slave, PIO mode, high-speed master-code entry, suspend/resume reset, GPIO recovery, and adapter registration for each supported register layout.
