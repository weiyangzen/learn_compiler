# Research: sources/linux/include/media/i2c/ds90ub9xx.h

## Purpose
Defines platform data shared by TI DS90UB9xx FPD-Link serializer drivers.

## Important APIs/Data Structures
- struct ds90ub9xx_platform_data contains deserializer RX port, I2C ATR pointer, and back-channel clock rate.

## Control Flow
The deserializer or board layer instantiates serializers with port and ATR context; the serializer driver uses this to route I2C transactions and configure the back channel.

## Dependencies
- linux/types.h
- Forward declaration of struct i2c_atr.

## Integration Points
- Integrates serializers with an I2C address translator and deserializer port topology.
- The port field links remote serializers to a specific RX input in the deserializer/media graph.

## Risks
- A stale or missing ATR pointer prevents remote I2C access.
- Wrong port assignment can bind the serializer to the wrong camera link.
- Back-channel rate must be compatible with the deserializer and cabling.

## Test/Build Signals
Compile DS90UB9xx drivers and validate remote I2C enumeration, per-port media links, and stable back-channel communication.
