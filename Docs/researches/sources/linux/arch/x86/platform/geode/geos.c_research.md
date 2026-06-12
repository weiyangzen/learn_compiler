# Research: sources/linux/arch/x86/platform/geode/geos.c

## Purpose
This file detects Traverse Technologies GEOS boards on Geode hardware and registers board-specific LEDs and a reset key.

## Important APIs/Data Structures
- `register_geos()` maps GEOS GPIO assignments into the shared Geode helper layer.
- `geos_init()` performs DMI-based board detection and is the only entry point.
- `geos_leds[]` encodes three LED GPIOs and their default-on states.

## Control Flow
- `device_initcall(geos_init)` runs during device setup.
- The code exits on non-Geode systems, then checks DMI vendor `Traverse Technologies` and product `Geos`.
- On a match it logs identification and registers one restart key plus three LEDs.

## Dependencies
- Depends on `is_geode()`, DMI data, and `geode-common` helpers.

## Integration Points
- Produces generic GPIO key and LED platform devices through the shared Geode adapter.

## Risks
- Detection depends entirely on DMI correctness.
- GPIO mappings are board-specific constants with no runtime validation.

## Test/Build Signals
- Built when `CONFIG_GEOS` is enabled.
- Successful recognition emits a kernel info log with the matched vendor/product string.
