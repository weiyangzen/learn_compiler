# Research: sources/linux/drivers/leds/leds-ot200.c

## Purpose
This file implements LED support for Bachmann OT200 boards. It exposes three back-panel LEDs and seven front-panel LEDs controlled by two fixed I/O ports.

## Important APIs/Data Structures
`struct ot200_led` stores a LED class device, fixed name, I/O port, and bit mask. The static `leds[]` array defines all ten LEDs. Global cached bytes `leds_back` and `leds_front` mirror write-only port state, protected by `value_lock`.

## Control Flow
Probe registers all static LED class devices, initializes cached front and back values, turns all front LEDs off, and turns the init LED on by writing ports `0x49` and `0x5a`. Brightness changes select the appropriate cached byte by port, set or clear the LED bit, write the full byte to the port, and release the spinlock.

## Dependencies
The driver depends on platform devices, I/O port access, LED class APIs, spinlocks, and static board-specific port assignments.

## Integration Points
The platform alias is `leds-ot200`. User space sees fixed LED names such as `led_run`, `led_init`, `led_err`, and `led_1` through `led_7`. The hardware integration is direct `outb()` to fixed ports without resource discovery in this file.

## Risks
The driver cannot read current state and relies entirely on cached globals, so external firmware or another driver touching the same ports can desynchronize LED state. It does not request I/O regions before writing fixed ports. The static LED array limits the driver to one board instance.

## Test/Build Signals
Build signals include I/O port and LED class support. Runtime signals include ten registered LEDs, initial port writes setting only the init LED, and correct cached bit updates when toggling each LED.
