# Research: sources/linux/drivers/leds/leds-locomo.c

## Purpose
`leds-locomo.c` drives two LEDs on Sharp Locomo companion hardware: amber charge and green mail/NAND activity.

## Important APIs/Data Structures
The driver defines two static `struct led_classdev` objects. Brightness callbacks call `locomoled_brightness_set()` with either `LOCOMO_LPT0` or `LOCOMO_LPT1`.

## Control Flow
Module init registers a `locomo_driver` for `LOCOMO_DEVID_LED`. Probe registers both LED class devices. Brightness writes disable local IRQs, write either `LOCOMO_LPT_TOFH` or `LOCOMO_LPT_TOFL` to the Locomo mapped register offset, and restore IRQs.

## Dependencies
It depends on Locomo bus/device APIs, architecture Locomo hardware definitions, direct register writes, local IRQ protection, and LED class APIs.

## Integration Points
The driver binds through the Locomo bus rather than platform/I2C/SPI. Default triggers are `main-battery-charging` and `nand-disk`. The object is built from `CONFIG_LEDS_LOCOMO`.

## Risks
There is no module exit/unregister path in this file. Static LED class devices are shared across any instance, implying the hardware model expects one Locomo LED device. Direct register writes are tightly coupled to machine hardware.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LOCOMO` maps to `leds-locomo.o`. Hardware tests should confirm both LED offsets, trigger behavior, and active on/off writes under IRQ-disabled sections.
