# Research: sources/linux/drivers/leds/leds-net48xx.c

## Purpose
This file implements the Soekris net48xx error LED driver. It exposes one LED class device backed by SCx200 GPIO line 20.

## Important APIs/Data Structures
The file uses one static `struct led_classdev` named `net48xx_error_led` and a static platform-device pointer. `net48xx_error_led_set()` writes brightness as a boolean GPIO value through `scx200_gpio_ops.gpio_set()`.

## Control Flow
Module init first verifies that `scx200_gpio_ops.dev` exists, then registers a platform driver and creates a simple platform device. Probe registers the static LED class device. Module exit unregisters the platform device and driver. Brightness changes directly set GPIO 20 high for nonzero brightness and low for off.

## Dependencies
The driver depends on SCx200 GPIO support, NSC GPIO headers, platform-device helpers, I/O support, LED class APIs, and module init/exit registration.

## Integration Points
This is board-specific and self-instantiates through a platform device named `net48xx-led`. User space sees the LED name `net48xx::error`. Hardware integration is via the global `scx200_gpio_ops`.

## Risks
The driver assumes GPIO line 20 is the error LED and that `scx200_gpio_ops` has been initialized by another driver. The LED class device is static, so only one instance is possible. No readback or error reporting exists for GPIO writes.

## Test/Build Signals
Build signals include SCx200 GPIO availability. Runtime signals include module init returning `-ENODEV` when SCx200 GPIO is absent, one registered LED on matching hardware, and GPIO 20 toggling with LED brightness.
