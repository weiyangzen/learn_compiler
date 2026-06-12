# Research: sources/linux/drivers/i2c/busses/i2c-isch.c

## Purpose

This driver exposes the Intel SCH chipset SMBus controller as an I2C-class SMBus adapter. It supports Intel SCH parts such as AF82US15W, AF82US15L, and AF82UL11L and is derived from the PIIX4 SMBus driver model.

## Important APIs/Data Structures

`struct sch_i2c` embeds `struct i2c_adapter` and stores the mapped SMBus I/O base. Small inline accessors wrap `ioread8`, `iowrite8`, `ioread16`, and `iowrite16`.

The main I2C core entry is `sch_access()`, exposed through `struct i2c_algorithm smbus_algorithm` as `.smbus_xfer`. Supported functionality is SMBus quick, byte, byte data, word data, and block data. `backbone_speed` is a module parameter used to initialize the host clock divider if firmware left it unset.

## Control Flow

Probe obtains an I/O resource, maps it with `devm_ioport_map()`, fills adapter fields, names the adapter from the I/O address, and registers it with `devm_i2c_add_adapter()`.

`sch_access()` first checks that the host status register is not busy and initializes the clock divider if needed. It then programs address, command, data registers, and the transaction size field for the requested SMBus protocol. For writes it copies payload into host data or block data registers. It calls `sch_transaction()` to set the start bit and poll the status register until the busy bit clears or a 500 ms timeout expires. On read success it extracts byte, word, or block data back into `union i2c_smbus_data`.

## Dependencies

The driver depends on the platform bus, I/O port resources, Linux I2C/SMBus core, `read_poll_timeout()`, and device-managed allocation/mapping. It does not use interrupts; all transaction completion is polling based.

## Integration Points

The platform driver name is `"isch_smbus"` and it registers a hardware-monitoring class adapter. It is typically instantiated by chipset/platform code that discovers the SCH SMBus I/O range. Consumers interact through the SMBus API rather than raw I2C `.xfer`.

## Risks

Bus collision handling warns that the bus may remain locked until hard reset. The fallback clock-divider logic assumes a 33 MHz backbone and may run closer to 75 kHz on 25 MHz hardware, which is safe but changes timing. Block read length validation returns `-EPROTO` if hardware reports invalid length. Unsupported I2C/SMBus transaction types return `-EOPNOTSUPP`, so callers requiring plain I2C transfers will not work.

## Test/Build Signals

Build signals are successful compilation of the platform driver and no missing I/O accessor symbols. Runtime signals include adapter registration as `"SMBus SCH adapter at xxxx"`, successful SMBus byte/word/block operations, and absence of `"SMBus Timeout!"`, `"SMBus is not ready"`, or `"Error: no response!"` logs during client probing.
