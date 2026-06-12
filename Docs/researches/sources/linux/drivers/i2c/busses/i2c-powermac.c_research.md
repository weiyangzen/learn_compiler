# Research: sources/linux/drivers/i2c/busses/i2c-powermac.c

## Purpose

This file registers Linux I2C adapters for Apple PowerMac low-level I2C buses and bridges Linux SMBus/I2C requests to the `pmac_low_i2c` firmware/platform abstraction. It also performs custom child-device registration to compensate for Apple device-tree conventions.

## Important APIs and Data Structures

The adapter uses `i2c_powermac_algorithm`, which provides both `.smbus_xfer` and `.xfer`. The underlying bus object is `struct pmac_i2c_bus`, stored as adapter data and supplied as platform data. `i2c_powermac_quirks` limits generic I2C transfers to one message.

Important helper functions are `i2c_powermac_smbus_xfer()`, `i2c_powermac_xfer()`, `i2c_powermac_register_devices()`, `i2c_powermac_get_addr()`, and `i2c_powermac_get_type()`.

## Control Flow

SMBus transfers translate Linux SMBus sizes into a PowerMac mode, optional one-byte subaddress, buffer pointer, and length. Reads with command bytes use combined mode; writes use standard/subaddress modes. The driver opens the PMac bus, sets mode, calls `pmac_i2c_xfer()`, copies word reads back to `data->word`, and closes the bus.

Generic I2C transfers reject ten-bit addressing and support one message only. They open the bus, set standard mode, call `pmac_i2c_xfer()` with the 8-bit address, close the bus, and return either the error or one completed message.

Probe receives a `pmac_i2c_bus`, gets its preallocated adapter, derives a legacy-compatible name from keywest/PMU/SMU bus type and channel, clears `adapter->dev.of_node` before `i2c_add_adapter()` to avoid automatic child registration, then restores the OF node and manually registers children. Child registration derives addresses from `reg`, `i2c-address`, or known node-name workarounds and prefixes modaliases with `MAC,`.

## Dependencies

The file depends on PowerMac-specific `<asm/pmac_low_i2c.h>`, OF node helpers, IRQ parsing from OF, platform devices, and the Linux I2C core. It is architecture/platform-specific and does not own low-level controller registers.

## Integration Points

The platform driver name is `i2c-powermac`. Platform data must be a valid `struct pmac_i2c_bus`. The custom child registration integrates old Apple device-tree nodes with Linux I2C client creation and intentionally avoids matching generic drivers unless they use `MAC,`-prefixed modaliases. It also probes missing Onyx audio codecs on `k2-i2c` buses.

## Risks

SMBus block reads are documented as not matching the expected SMBus API because the returned length handling is non-standard. Generic I2C is limited to one message. Child instantiation has several compatibility workarounds and can miss devices with unusual address/type properties. Remove clears the externally supplied adapter structure after unregistering, so ownership assumptions with the PMac low-level layer are important.

## Test and Build Signals

Build requires PowerMac low-level I2C support and OF APIs. Runtime validation should check adapter registration for keywest, PMU, and SMU bus types, SMBus byte/word/block operations, one-message generic I2C, manual child creation with `MAC,` modaliases, IRQ propagation to clients, and missing-Onyx probing behavior.
