# Research: sources/linux/drivers/leds/leds-mc13783.c

## Purpose
This file implements LED support for Freescale/NXP MC13783, MC13892, and MC34708 PMICs. It registers LED class devices based on platform data or device tree and writes brightness fields in device-specific LED control registers.

## Important APIs/Data Structures
`struct mc13xxx_led_devtype` describes per-PMIC LED ID range, register count, and LED control base. `struct mc13xxx_leds` holds the parent MFD pointer, devtype, and LED array. `mc13xxx_led_set()` maps LED IDs to register numbers and bit shifts, then updates the appropriate brightness field with `mc13xxx_reg_rmw()`. `mc13xxx_led_probe_dt()` converts DT `leds` child data into platform-data-style entries.

## Control Flow
The platform driver uses `module_platform_driver_probe()` and platform IDs to select a devtype. Probe gets platform data or parses the parent DT `leds` node, writes initial LED control registers from `led-control`, allocates LED class devices, validates IDs and duplicates, assigns names/triggers, and registers class devices. Brightness changes compute the device-specific field layout and write the new value.

## Dependencies
The driver depends on the MC13xxx MFD core, MC13xxx LED ID definitions/platform data, OF parsing when enabled, platform bus IDs, and LED class registration.

## Integration Points
It is a child of an MC13xxx MFD device. DT integration expects a `leds` child node under the parent with `led-control` and LED child nodes with `reg`, `label`, and optional default trigger. The LED class devices are registered on the parent device rather than the LED platform device.

## Risks
`mc13xxx_led_set()` uses `BUG()` for unexpected IDs, so validation at probe is critical. Duplicate LED detection uses `1 << id`, which can overflow if future IDs exceed the width of `u32 init_led`. The DT parser increments the platform-data index only when a `reg` property is present, so malformed child nodes are silently ignored until no LEDs remain.

## Test/Build Signals
Build signals include MC13xxx MFD and platform ID coverage. Runtime signals include successful writing of initial LED control registers, LED class registration for valid IDs, brightness writes affecting the right register fields, and clean unregister of manually registered LEDs on remove.
