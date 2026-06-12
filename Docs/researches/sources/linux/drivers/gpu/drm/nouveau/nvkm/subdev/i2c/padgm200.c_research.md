# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgm200.c

## Purpose
Implements GM200 pad mode control and pad factories for GM200-style I2C/AUX pads.

## Important APIs/Data Structures
Exports `gm200_i2c_pad_mode`, `gm200_i2c_pad_s_new`, and `gm200_i2c_pad_x_new`, with function tables that create GM200 AUX channels and compatible buses.

## Control Flow
Base discovery creates pads through the GM200 factories. Runtime acquire/release switches pad mode for I2C or AUX users before and after transfers.

## Dependencies
Depends on `pad.h`, `auxch.h`, and `bus.h`.

## Integration Points
Used by GM200 I2C descriptors and by later display code that needs pad arbitration around DP AUX/DDC operations.

## Risks
GM200 pad mode registers can interact with firmware/GSP display ownership. Incorrect mode switching may produce intermittent AUX or DDC failures.

## Test/Build Signals
Runtime signals include working DP AUX, DDC, and HPD on GM200-generation boards with no pad mode warnings.
