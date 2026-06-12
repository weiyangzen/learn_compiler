# Research: sources/linux/drivers/leds/trigger/ledtrig-gpio.c

## Purpose
This trigger drives an LED from a GPIO input event, useful for wiring switch or signal GPIOs to LED state changes.

## Important APIs/Data Structures
`struct gpio_trig_data` stores the GPIO descriptor, IRQ number, desired brightness, and LED class device pointer. The trigger exposes `desired_brightness` as a sysfs attribute.

## Control Flow
Activation allocates state, reads the trigger GPIO from device properties, requests an IRQ for edge changes, and applies initial LED state. The IRQ handler samples the GPIO and sets either `desired_brightness` or `LED_OFF`. Deactivation frees the IRQ/GPIO-managed resources through trigger cleanup.

## Dependencies
It depends on GPIOLIB, GPIO consumer APIs, IRQ handling, LED trigger APIs, and firmware/device properties that identify the GPIO.

## Integration Points
LED device nodes can provide the GPIO property consumed by this trigger. Users activate the `gpio` trigger and adjust `desired_brightness` through sysfs.

## Risks
Missing or wrong GPIO firmware properties cause activation failure. IRQ polarity and GPIO active state must match the board wiring. The IRQ handler must remain lightweight and only uses LED brightness operations safe from that context.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_GPIO`. Runtime signals include a successful `gpio` trigger activation, a `desired_brightness` attribute, IRQ registration, and LED changes as the GPIO toggles.
