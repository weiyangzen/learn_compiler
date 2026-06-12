# Research: sources/linux/drivers/i2c/busses/i2c-at91-core.c

## Purpose
This file is the shared platform-driver core for Atmel/Microchip AT91 TWI I2C controllers. It owns device matching, MMIO/IRQ/clock setup, adapter registration, runtime/system power management, and dispatch into either master or experimental slave support.

## Important APIs/Data Structures
- `at91_twi_read()` / `at91_twi_write()` wrap relaxed MMIO access for other AT91 files.
- `at91_disable_twi_interrupts()`, `at91_twi_irq_save()`, and `at91_twi_irq_restore()` centralize interrupt masking.
- `at91_init_twi_bus()` performs common reset and chooses `at91_init_twi_bus_master()` or `at91_init_twi_bus_slave()`.
- Static `struct at91_twi_pdata` instances describe SoC capabilities: clock divider limits, hold/filter support, alternative command support, FIFO-related lock handling, and CLEAR command support.
- `at91_twi_devtypes` and `atmel_twi_dt_ids` map platform IDs / compatible strings to pdata.

## Control Flow
`at91_twi_probe()` allocates `struct at91_twi_dev`, maps the register resource, records the physical address, resolves pdata, gets the IRQ and clock, initializes the `i2c_adapter`, detects slave mode via `i2c_detect_slave_mode()`, and calls the master or slave probe helper. After `at91_init_twi_bus()`, it enables runtime PM autosuspend and registers the numbered adapter. Remove unregisters the adapter and disables runtime PM. Resume reinitializes the hardware after restoring the clock/pinctrl state.

## Dependencies
Depends on Linux platform-device, OF matching, clocks, MMIO, pinctrl, runtime PM, and the I2C core. It includes `i2c-at91.h` and relies on sibling implementation files for master/slave algorithms.

## Integration Points
The exported-in-compilation helpers are used by `i2c-at91-master.c` and `i2c-at91-slave.c`. Device tree compatibility controls feature flags, while `i2c_add_numbered_adapter()` exposes the bus to child I2C devices. Runtime PM callbacks interact with clock and pinctrl state.

## Risks
Incorrect pdata selection changes register programming assumptions and can break clocking, filters, alt-command mode, or recovery. Resume calls `at91_init_twi_bus()` after PM state changes, so stale `slave_detected` or slave register state can affect role restoration. `subsys_initcall()` makes ordering earlier than many platform drivers, which is intentional but sensitive to dependencies.

## Test/Build Signals
Build coverage should include `CONFIG_I2C_AT91` with OF and non-OF platform ID paths. Runtime smoke signals are successful probe, hw version logging, adapter creation, suspend/resume without lost clock state, and successful master/slave dispatch depending on firmware configuration.
