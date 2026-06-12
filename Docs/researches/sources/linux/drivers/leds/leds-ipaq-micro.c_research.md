# Research: sources/linux/drivers/leds/leds-ipaq-micro.c

## Purpose
`leds-ipaq-micro.c` exposes the iPAQ H3xxx Atmel micro companion notification LED as a Linux LED with brightness and blink controls.

## Important APIs/Data Structures
The driver uses one static `struct led_classdev` named `led-ipaq-micro`. It sends `struct ipaq_micro_msg` messages with ID `MSG_NOTIFY_LED` to the MFD companion via `ipaq_micro_tx_msg_sync()`.

## Control Flow
Probe registers the LED. Brightness writes build a four-byte command for the green LED: nonzero brightness requests a long on-time and short off-time, while off reverses that. Blink writes validate on/off delays against `IPAQ_LED_MAX_DUTY`, default zero/zero to 100 ms each, convert milliseconds to deciseconds, and send the command synchronously.

## Dependencies
The file depends on the iPAQ micro MFD API, platform-device probing, LED class APIs, and synchronous companion-controller message transport.

## Integration Points
The platform driver is named `ipaq-micro-leds` and expects to be a child below the iPAQ micro MFD hierarchy. The object is built from `CONFIG_LEDS_IPAQ_MICRO`.

## Risks
Parent data is reached through `led_cdev->dev->parent->parent`, which is topology-sensitive. The protocol comments indicate some command bytes are ignored or have special 0-as-256 semantics, so timing behavior depends on companion firmware interpretation.

## Test/Build Signals
Build signal: `CONFIG_LEDS_IPAQ_MICRO` maps to `leds-ipaq-micro.o`. Tests should cover brightness command bytes, blink delay conversion including zero/zero defaults and max-duty rejection, and parent MFD data lookup.
