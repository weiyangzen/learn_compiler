# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padg94.c

## Purpose
Implements G94 pad mode control and pad factories for shared and external G94-style pads.

## Important APIs/Data Structures
Exports `g94_i2c_pad_mode`, `g94_i2c_pad_s_new`, and `g94_i2c_pad_x_new`. Function tables attach G94 AUX and appropriate bus constructors to the pad.

## Control Flow
Base discovery asks for shared (`s`) or per-CCB/external (`x`) pads. During transfers, acquire/release calls `g94_i2c_pad_mode` to switch the hardware pad between off, I2C, and AUX modes.

## Dependencies
Depends on `pad.h`, `auxch.h`, and `bus.h`.

## Integration Points
Used by G94 and related I2C function descriptors for BIOS entries that share pads across DDC and AUX uses.

## Risks
Mode bits are hardware-specific. Incorrect mode switching can make DDC and DP AUX interfere on hybrid pads.

## Test/Build Signals
Runtime signs are working DDC and AUX on the same physical output without stuck pad ownership or HPD failures.
