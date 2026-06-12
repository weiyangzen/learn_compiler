# Research: sources/linux/drivers/leds/leds-wrap.c

## Purpose
This module exposes three PCEngines WRAP board LEDs through SCx200 GPIO lines.

## Important APIs/Data Structures
Three static `led_classdev` objects represent power, error, and extra LEDs. GPIO numbers are fixed constants. Hardware operations use `scx200_gpio_set_low()`, `scx200_gpio_set_high()`, and `scx200_gpio_present()`.

## Control Flow
Module init checks for SCx200 GPIO presence, registers a platform driver, and creates a simple platform device. Probe registers the three static LED class devices with devm cleanup. Each brightness setter drives the corresponding GPIO low for on and high for off. Exit unregisters the platform device and driver.

## Dependencies
The driver depends on SCx200 GPIO support, platform devices, LED class, and x86-style board hardware.

## Integration Points
The driver self-creates its `wrap-led` platform device. LED names are fixed: `wrap::power`, `wrap::error`, and `wrap::extra`; the power LED defaults to `default-on`.

## Risks
The static class devices imply only one board instance. GPIO polarity is active-low and hard-coded. If `platform_device_register_simple()` fails, driver unregister cleanup is manual. There is no DT or ACPI discovery.

## Test/Build Signals
Build with SCx200 GPIO headers and LED class. Runtime checks should verify SCx200 detection, platform self-registration, active-low GPIO toggling for all three LEDs, and cleanup on init failure.
