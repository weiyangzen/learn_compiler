# Research: sources/linux/drivers/leds/flash/leds-rt8515.c

## Purpose
This platform driver supports the Richtek RT8515 flash/torch LED device using two GPIO enable lines rather than a register interface. It exposes torch brightness by pulsing GPIOs, flash strobe with a software powerdown timer, LED flash class controls, and optional V4L2 flash support.

## Important APIs/Data Structures
- `struct rt8515` stores LED flash class device, device pointer, V4L2 handle, mutex, optional regulator, flash/torch GPIOs, timer, timeout, and calculated intensity caps.
- `rt8515_gpio_brightness_commit` toggles a GPIO line to step brightness.
- LED callback `rt8515_led_brightness_set` drives torch mode.
- Flash callbacks are `rt8515_led_flash_strobe_set`, `rt8515_led_flash_strobe_get`, and `rt8515_led_flash_timeout_set`.
- `rt8515_determine_max_intensity` derives software intensity limits from device-tree resistor values and current limits.

## Control Flow
Probe allocates state, claims `enf` and `ent` GPIOs, gets the first child fwnode, computes flash and torch maximum intensity from `richtek,rfs-ohms`, `richtek,rts-ohms`, `flash-max-microamp`, and `led-max-microamp`, reads or defaults flash timeout, initializes the powerdown timer, registers the LED flash class device, and attempts V4L2 flash registration. Torch brightness pulses the torch GPIO or drives it high for maximum brightness. Flash strobe pulses the flash GPIO, arms the timer, and turns outputs off on timeout or explicit disable.

## Dependencies
The driver depends on `GPIOLIB`, platform devices, firmware properties, timers, mutexes, LED flash class, and optional V4L2 flash LED class. The source includes regulator support, but probe does not acquire or use a regulator in this implementation.

## Integration Points
The OF compatible is `richtek,rt8515`. Parent properties include `richtek,rfs-ohms` and `richtek,rts-ohms`; the child LED node provides `flash-max-microamp`, `led-max-microamp`, and optional `flash-max-timeout-us`. GPIOs are named `enf` for flash and `ent` for torch.

## Risks
The hardware lacks a normal register interface, so brightness control relies on precise GPIO pulse counts and microsecond delays. If resistor or current properties are missing, the driver logs errors and falls back to hardware maxima. The optional regulator field is unused by probe, which is notable if board power sequencing requires regulator control. V4L2 registration failure is logged but does not fail LED class registration.

## Test/Build Signals
Build with `CONFIG_LEDS_RT8515`. Runtime signals include successful GPIO acquisition, LED flash class registration, torch brightness causing pulse trains, flash strobe arming `powerdown_timer`, timeout-based output shutdown, and optional V4L2 flash device creation.
