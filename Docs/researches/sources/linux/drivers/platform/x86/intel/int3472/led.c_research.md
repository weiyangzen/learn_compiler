# Research: sources/linux/drivers/platform/x86/intel/int3472/led.c

## Purpose
This helper registers GPIO-backed LED class devices for INT3472 privacy or strobe GPIOs and creates LED lookup entries for camera sensor drivers.

## Important APIs/Data Structures
`struct int3472_led` instances are stored in the parent INT3472 discrete device. Each helper fills a `led_classdev`, stores the GPIO descriptor, and creates a `led_lookup_data` mapping provider/con_id to the sensor device name.

## Control Flow
`skl_int3472_register_led()` checks capacity, names the LED from the sensor ACPI name and connection ID, registers the LED class device, adds a lookup entry, and increments the LED count. Brightness changes call `int3472_led_set()`, which sets the GPIO value. Cleanup removes lookups, unregisters class devices, and releases GPIOs.

## Dependencies
The file depends on GPIO consumer descriptors, LED class registration, ACPI sensor naming, and INT3472 platform-data structures.

## Integration Points
`discrete.c` calls this helper for privacy LED and strobe GPIO types. Sensor or camera pipeline code can resolve LED resources through the LED lookup table.

## Risks
LED naming replaces only the first colon in the ACPI name, so unusual names could still contain characters userspace dislikes. Capacity is bounded by `INT3472_MAX_LEDS`. GPIO polarity is decided earlier by `discrete.c`.

## Test/Build Signals
Runtime signals include LED class entries named like `<sensor>::privacy_led` or `<sensor>::ir_flood_led` and GPIO changes when brightness is written. Build signal is clean linkage into `intel_skl_int3472_discrete`.
