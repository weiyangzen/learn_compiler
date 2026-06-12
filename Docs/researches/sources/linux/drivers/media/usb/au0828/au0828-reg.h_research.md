# Research: sources/linux/drivers/media/usb/au0828/au0828-reg.h

## Purpose
This header names AU0828 bridge registers and bit constants used by core, I2C, audio, video, and board-reset code.

## Important APIs/data structures
It defines generic GPIO-like registers `REG_000` through `REG_003`, sensor/video registers `AU0828_SENSORCTRL_100` and `AU0828_SENSORCTRL_VBI_103`, I2C registers from `0x200` through `0x2ff`, audio register `AU0828_AUDIOCTRL_50C`, bridge register `REG_600`, I2C trigger/status bits, and clock divider constants.

## Control flow
There is no executable logic. The constants drive register reads/writes through `au0828_read()` and `au0828_write()` macros and functions.

## Dependencies
The header is consumed by `au0828.h`, `au0828-i2c.c`, `au0828-video.c`, and board code. It has no external include requirements.

## Integration points
I2C timing and ACK handling, analog stream enablement, I2S audio mode, bridge power-up, and GPIO reset sequencing all depend on these numeric definitions.

## Risks
Many register names are provisional, as noted by the file comment. Renaming is safe only if all uses move together; changing values risks hard-to-debug hardware failures.

## Test/build signals
Compile-time checks catch missing names. Runtime signals include working I2C, successful bridge power-up, analog capture start, and correct board GPIO reset behavior.
