# Research: sources/linux/arch/x86/platform/geode/geode-common.h

## Purpose
This header declares the shared Geode board helper interface used by multiple board-detection files in this directory.

## Important APIs/Data Structures
- `struct geode_led` carries a GPIO pin number and whether the LED should default on.
- `geode_create_restart_key(unsigned int pin)` declares the restart-button registration helper.
- `geode_create_leds(const char *label, const struct geode_led *leds, unsigned int n_leds)` declares the LED registration helper.

## Control Flow
- There is no runtime logic here; it provides compile-time structure and function declarations.

## Dependencies
- Includes `<linux/property.h>` because the implementation uses property and software-node helpers.

## Integration Points
- Included by `alix.c`, `geos.c`, `net5501.c`, and `geode-common.c`.

## Risks
- Mismatched expectations between board files and `geode-common.c` would surface only at compile time or during runtime registration.

## Test/Build Signals
- Build success confirms interface compatibility between the board files and the shared helper implementation.
