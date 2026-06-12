# Research: sources/linux/drivers/leds/leds-hp6xx.c

## Purpose
`leds-hp6xx.c` provides two fixed LED class devices for HP Jornada 6xx handhelds: a red charge LED and a green disk-activity LED.

## Important APIs/Data Structures
The driver uses two static `struct led_classdev` objects. Brightness callbacks `hp6xxled_green_set()` and `hp6xxled_red_set()` directly manipulate SH/HD64461 hardware registers via `inb/outb` and `inw/outw`.

## Control Flow
Probe registers the red LED and then the green LED with devm LED registration. Brightness writes read the relevant hardware register and clear or set the LED bit; the hardware appears active-low because nonzero brightness clears the LED bit.

## Dependencies
It depends on HP6xx machine headers, HD64461 register definitions, direct port I/O, platform-device probing, and LED class APIs.

## Integration Points
The platform driver is named `hp6xx-led`; aliases allow platform-device matching. Default triggers are `hp6xx-charge` and `disk-activity`. The object is built from `CONFIG_LEDS_HP6XX`.

## Risks
This is machine-specific direct I/O with static LED objects, so it is not reusable across hardware. There is no locking around read/modify/write register operations, relying on the platform context and simple hardware.

## Test/Build Signals
Build signal: `CONFIG_LEDS_HP6XX` maps to `leds-hp6xx.o`. Hardware tests should verify active-low behavior, default trigger attachment, and suspend/resume LED core flag behavior.
