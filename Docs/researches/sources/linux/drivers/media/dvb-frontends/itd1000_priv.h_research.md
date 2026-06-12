# Research: sources/linux/drivers/media/dvb-frontends/itd1000_priv.h

## Purpose
`itd1000_priv.h` holds private state and register names for the ITD1000 tuner implementation.

## Important APIs/Data Structures
`struct itd1000_state` stores the public config pointer, I2C adapter, computed LO frequency, and `shadow[256]` register cache used by the FlexCop read workaround. `enum itd1000_register` names registers from `VCO_CHP1` at `0x65` through reserved addresses near `0x9b`.

## Control Flow
There is no executable control flow. The `.c` file uses the enum names to write init tables, compute PLL settings, and maintain the shadow cache.

## Dependencies
The header assumes `struct itd1000_config` and `struct i2c_adapter` are declared before use. It is private to the driver implementation rather than a board-facing API.

## Integration Points
Only `itd1000.c` should include this header. The register enum ties symbolic names to hardware addresses used by the tuning tables.

## Risks
Changing enum ordering changes hardware register addresses. The shadow array documents a controller workaround; code using it must keep writes and reads synchronized.

## Test/Build Signals
Build failures would surface if private include order no longer provides `itd1000_config`. Runtime validation comes through ITD1000 tuning tests that exercise the named registers.
