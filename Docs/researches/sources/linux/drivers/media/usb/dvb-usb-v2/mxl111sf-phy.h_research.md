# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.h

## Purpose
This header declares the MxL111SF PHY, transport-interface, reset, mode, and IDAC helper functions.

## Important APIs/Data Structures
The API covers reset/mode (`mxl1x1sf_soft_reset()`, `mxl1x1sf_set_device_mode()`), tuner master control, USB output, MPEG TS input configuration, I2S setup/disable/configuration, SPI enable, tuner/demod initialization, BT656 disable, and `mxl111sf_idac_config()`.

## Control Flow
No runtime flow lives in the header. Callers invoke these helpers in a strict sequence from frontend attach/init and streaming control paths.

## Dependencies
It includes `mxl111sf.h` for `struct mxl111sf_state` and shared constants such as device mode definitions.

## Integration Points
`mxl111sf.c` uses this interface for device setup and endpoint routing. `mxl111sf-tuner.c` indirectly uses top master control through a callback supplied by the parent driver.

## Risks
The function signatures expose low-level hardware fields directly, so invalid combinations of serial/parallel mode, bit order, clock phase, or IDAC values can silently misconfigure the device.

## Test/Build Signals
Compile-time validation comes from matching definitions in `mxl111sf-phy.c`. Runtime validation is successful reset/init, correct transport stream data on EP4/EP5/EP6, and working antenna/IDAC behavior.
