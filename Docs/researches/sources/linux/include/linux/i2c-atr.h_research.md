# Research: sources/linux/include/linux/i2c-atr.h

## Purpose
This header defines the I2C Address Translator helper interface. ATR devices sit between an upstream adapter and one or more downstream adapters, assigning alias addresses so devices with conflicting real addresses can coexist behind translation hardware.

## Important APIs/Data Structures
`enum i2c_atr_flags` defines static mapping and passthrough behavior. `struct i2c_atr_ops` provides hardware callbacks `attach_addr()` and `detach_addr()` for programming or removing address aliases per channel. `struct i2c_atr_adap_desc` describes a downstream adapter, including channel ID, parent device, firmware node, and optional private alias pool. Public lifecycle APIs are `i2c_atr_new()`, `i2c_atr_delete()`, `i2c_atr_add_adapter()`, `i2c_atr_del_adapter()`, `i2c_atr_set_driver_data()`, and `i2c_atr_get_driver_data()`.

## Control Flow
A driver creates an ATR helper connected to an upstream parent adapter, then adds downstream adapters for each translated channel. As devices appear or disappear on child buses, the ATR core assigns aliases and calls the driver callbacks so hardware translation tables are updated. All child adapters must be removed before deleting the ATR helper.

## Dependencies
The header depends on `linux/i2c.h`, `linux/types.h`, firmware node handles, and driver-core device objects.

## Integration Points
It integrates with I2C core adapter creation, firmware-described downstream buses, serializer/deserializer or bridge chips that translate addresses, and drivers needing per-channel alias pools.

## Risks
Alias pool sizing is critical, especially with `I2C_ATR_F_STATIC`, where mappings are tied to device add/remove events and the pool must cover all expected devices. Passthrough can expose unmapped address conflicts. Driver callbacks must keep hardware tables synchronized with core state.

## Test/Build Signals
Build ATR provider drivers. Runtime signals include child adapter creation/removal, alias assignment and release, conflicting downstream addresses, static versus dynamic mapping, passthrough behavior, and cleanup ordering before `i2c_atr_delete()`.
