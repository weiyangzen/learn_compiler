# Research: sources/linux/drivers/i2c/busses/i2c-thunderx-pcidrv.c

## Purpose
This file provides the PCI glue driver for Cavium ThunderX/Octeon TWSI I2C controllers. It instantiates and configures the shared Octeon I2C core state for ThunderX PCI devices, wires interrupt enable/disable callbacks, configures clocks and adapter metadata, and optionally sets up SMBus alert.

## Important APIs and Data Structures
The driver uses `struct octeon_i2c` from `i2c-octeon-core.h` rather than defining its own controller state. It fills register offsets (`sw_twsi`, `twsi_int`, `sw_twsi_ext`, `mode`, block-control/status/FIFO), clock rates, interrupt callback pointers, wait queue, adapter, SMBus alert fields, and MMIO base.

`thunderx_i2c_algo` delegates `.xfer` to `octeon_i2c_xfer` and advertises I2C, SMBus emulation except quick, SMBus read block data, and block process call. Interrupt helpers manipulate ThunderX W1S/W1C interrupt enable registers for core and high-level-controller status bits.

## Control Flow
PCI probe allocates `octeon_i2c`, enables the device with managed PCI helpers, requests regions, maps BAR0, obtains the system clock from DT clock or ACPI properties with defaults, reads `clock-frequency`, initializes the wait queue and callback hooks, allocates one MSI-X vector, requests the shared Octeon ISR, initializes low-level hardware, adjusts OcteonTX2 reference frequency for low-speed bus settings, programs the TWSI clock, initializes the I2C adapter, registers it, and attempts SMBus alert setup.

Remove unregisters SMBus alert, disables/releases the clock, and deletes the adapter.

## Dependencies
This file depends on PCI, ACPI/OF, clock framework, I2C core, SMBus alert helpers, MSI-X IRQ allocation, and the shared Octeon I2C core. It binds PCI vendor Cavium and device ID `0xa012`.

## Integration Points
The driver is the ThunderX PCI front end for `i2c-octeon-core`. It plugs in interrupt enable/disable functions, uses `octeon_i2c_init_lowlevel`, `octeon_i2c_set_clock`, `octeon_i2c_isr`, `octeon_i2c_xfer`, and `octeon_i2c_recovery_info`, and exposes the resulting adapter to the I2C core. SMBus alert setup uses the OF IRQ on the device node and creates an alert-response-address client.

## Risks
Most transfer behavior is delegated to the shared Octeon core, so this file's risks are integration/configuration mistakes: wrong register offsets, missing clock properties leading to defaults, incomplete ACPI SMBus alert support, and cleanup ordering. `thunder_i2c_smbus_remove` unregisters `i2c->ara` even if alert setup failed; this depends on `i2c_unregister_device` tolerating NULL. Error paths before adapter registration must still release clocks correctly.

## Test and Build Signals
Build requires PCI, I2C, SMBus, and Octeon core support. Runtime tests should cover PCI probe/remove, MSI-X interrupt delivery, adapter registration, clock-frequency property/default handling, OcteonTX2 low-speed reference adjustment, standard I2C and advertised SMBus operations, bus recovery via the core, and SMBus alert setup success/failure on DT systems.
