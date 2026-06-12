# Research: sources/linux/drivers/leds/leds-bd2606mvv.c

## Purpose
This I2C driver supports the ROHM BD2606MVV LED controller. It exposes up to six LED outputs with simple brightness control.

## Important APIs/Data Structures
The driver state stores the I2C client and per-channel LED class devices. Register macros define enable/current register layout for the BD2606MVV channels. Each LED entry records its channel number and classdev metadata parsed from firmware.

## Control Flow
Probe allocates device state, parses firmware child nodes for channel ids and LED naming data, initializes the chip into a known off state, assigns brightness callbacks, and registers each LED. Brightness writes translate LED core brightness into the controller channel register and toggle channel enable state. Remove is devres-oriented where possible, so class devices unregister with the parent.

## Dependencies
It depends on I2C, LED class, firmware child node parsing, and register writes through SMBus/I2C helpers.

## Integration Points
The I2C device is matched by compatible/id table, and child LED nodes describe physical outputs. User space interacts through ordinary LED brightness files and optional default triggers supplied by firmware.

## Risks
The file is small but hardware-index sensitive: invalid or duplicate channel ids can map two class devices to the same output if validation regresses. Brightness range must match the chip current register width. Without a regmap cache, all state changes depend on successful I2C transactions.

## Test/Build Signals
Build validation is clean compilation with I2C and LED class enabled. Runtime checks should include all supported channel indices, invalid firmware rejection, LED-off initialization, brightness writes at zero and maximum, and no duplicate channel registration.
