# Research: sources/linux/drivers/leds/leds-upboard.c

## Purpose
This platform driver exposes LEDs controlled by the UP Board FPGA MFD as binary LED class devices.

## Important APIs/Data Structures
`struct upboard_led` stores a `regmap_field` and LED class device. `struct upboard_led_profile` maps fixed LED names to bit positions. Two static profiles describe UP and UP2 board variants.

## Control Flow
`upboard_led_probe()` reads the parent `upboard_fpga` type, selects the matching LED profile, then for each profile entry allocates a LED, allocates a one-bit regmap field in `UPBOARD_REG_FUNC_EN0`, sets brightness get/set callbacks, and registers the LED. Brightness writes store `brightness != LED_OFF` to the bit.

## Dependencies
The driver depends on the UP Board FPGA MFD, regmap fields, platform devices, and LED class.

## Integration Points
The parent MFD supplies board type and regmap. The driver exposes fixed LED names such as `upboard:yellow:status`; no DT child parsing is used.

## Risks
Only two FPGA board types are supported. LEDs are binary despite using LED class brightness. Regmap field allocation depends on stable bit definitions in the parent MFD.

## Test/Build Signals
Build with `upboard-fpga` MFD support and regmap. Runtime checks should verify profile selection for UP and UP2, read/write behavior for each bit, and unknown board type rejection.
