# Research: sources/linux/include/linux/i2c.h

## Purpose
This is the main Linux I2C core header. It defines I2C clients, drivers, adapters, algorithms, timing data, recovery data, adapter quirks, transfer and SMBus APIs, device instantiation helpers, driver registration macros, firmware lookup helpers, OF/ACPI integration, locking helpers, and disabled-configuration stubs.

## Important APIs/Data Structures
`struct i2c_driver` represents a device driver with probe/remove/shutdown, alert, command, detect, ID table, and flags. `struct i2c_client` represents a slave device with address, flags, adapter, device object, IRQs, optional slave callback, and debugfs state. `struct i2c_board_info` is the instantiation template. `struct i2c_algorithm` is the adapter transfer vtable for I2C, SMBus, atomic variants, functionality, and optional target/slave registration. `struct i2c_adapter` represents a bus segment, including algorithm, locks, device, bus number, recovery, quirks, Host Notify domain, regulator, and instantiated address bitmap. API groups cover master send/receive, `i2c_transfer()`, SMBus helpers, client creation, adapter/driver registration, DMA-safe buffers, functionality checks, OF/ACPI lookup, and bus suspend/resume marking.

## Control Flow
Adapter drivers register `struct i2c_adapter` with an algorithm. Client devices are created from firmware, board info, scanning, or dummy/ancillary helpers, then matched to `struct i2c_driver`. Transfer callers use simple master helpers, raw `i2c_transfer()`, or SMBus helpers; these route through adapter algorithm callbacks while core locks protect root or segment access. Adapter suspend/resume helpers take the root lock and set/clear a suspended bit so transfers can be rejected. Firmware helpers map OF or ACPI nodes to adapters and clients when the relevant config is reachable.

## Dependencies
The header depends on ACPI, device core, mutex/rtmutex, completion, regulator consumer, IRQ domains, OF, byte swapping, UAPI I2C definitions, and config symbols including `CONFIG_I2C`, `CONFIG_I2C_SLAVE`, `CONFIG_I2C_MUX`, `CONFIG_I2C_BOARDINFO`, `CONFIG_OF`, and `CONFIG_ACPI`.

## Integration Points
It is the contract between the I2C core, bus controller drivers, client device drivers, muxes, SMBus users, OF/ACPI enumeration, devres-managed helpers, userspace-created devices, Host Notify, and bus recovery code.

## Risks
Transfer lengths must fit `u16` message lengths. Detection callbacks receive a partial fake client and must only perform limited SMBus access. Adapter quirks must be enforced to avoid unsupported repeated starts, zero-length messages, or oversize transfers. Locking flags must match mux/root requirements. Disabled config stubs often return success or NULL-like values, so drivers must handle absent I2C support carefully.

## Test/Build Signals
Build with I2C enabled and disabled, slave mode on/off, mux support, OF, ACPI, and boardinfo. Runtime signals include adapter registration/removal, client probe/remove, master and SMBus transfers, atomic transfers, DMA-safe buffer handling, bus recovery, mux locking, suspend transfer rejection, OF/ACPI lookup reference handling, and Host Notify.
