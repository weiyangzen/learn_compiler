# Research: sources/linux/drivers/i2c/busses/i2c-at91-slave.c

## Purpose
This file provides experimental slave-mode support for AT91 TWI when `CONFIG_I2C_AT91_SLAVE_EXPERIMENTAL` is enabled and firmware requests slave mode.

## Important APIs/Data Structures
- `atmel_twi_interrupt_slave()` maps TWI slave status bits to Linux `i2c_slave_event()` callbacks.
- `at91_reg_slave()` and `at91_unreg_slave()` implement slave registration for the `i2c_algorithm`.
- `at91_twi_algorithm_slave` exposes `.reg_slave`, `.unreg_slave`, and `.functionality`.
- Uses `dev->smr` and `dev->slave` fields from `struct at91_twi_dev`.

## Control Flow
`at91_twi_probe_slave()` requests the IRQ and assigns the slave algorithm. `at91_reg_slave()` rejects multiple or ten-bit slaves, keeps runtime PM active, stores the slave client and SMR address field, reinitializes the bus, and enables SVACC. The ISR detects slave address access, decides read versus write direction, enables TXRDY/RXRDY/EOSACC, transfers bytes with the backend, and sends STOP on EOSACC. Unregistration clears state, reinitializes the bus, and releases runtime PM.

## Dependencies
Depends on the I2C slave framework, runtime PM, shared AT91 register accessors/macros, and the core AT91 platform file for role detection and adapter registration.

## Integration Points
Registered I2C slave backends receive `I2C_SLAVE_READ_REQUESTED`, `READ_PROCESSED`, `WRITE_REQUESTED`, `WRITE_RECEIVED`, and `STOP` events. The core `at91_init_twi_bus()` calls `at91_init_twi_bus_slave()` when slave mode is active.

## Risks
The implementation is single-slave only and rejects ten-bit addressing. Runtime PM is held while a slave is registered to prevent clock removal. ISR ordering must keep SVACC/EOSACC and RX/TX interrupts balanced; otherwise the device may miss STOP or keep stale byte state.

## Test/Build Signals
Build requires the experimental slave config. Runtime signals include successful slave client registration, correct address match in SMR, read and write callback ordering under an external master, STOP delivery, and clean unregister/re-register cycles.
