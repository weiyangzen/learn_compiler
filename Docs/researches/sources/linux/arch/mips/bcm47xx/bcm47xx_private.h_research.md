# Research: sources/linux/arch/mips/bcm47xx/bcm47xx_private.h

## Purpose
This private header centralizes internal BCM47xx helper declarations and the common `pr_fmt` prefix used by sources inside the directory.

## Important APIs/Data Structures
- Declares internal init helpers: `bcm47xx_prom_highmem_init()`, `bcm47xx_buttons_register()`, `bcm47xx_leds_register()`, `bcm47xx_bus_setup()`, and `bcm47xx_workarounds()`.
- Defines `pr_fmt(fmt)` as `"bcm47xx: " fmt` unless already provided.

## Control Flow
No runtime logic.

## Dependencies
- Linux kernel headers for logging macros and prototypes.

## Integration Points
Included by BCM47xx implementation files to share internal init APIs and consistent log prefixes.

## Risks
- Because this is an internal header, stale prototypes would cause compile errors across multiple BCM47xx sources.

## Test/Build Signals
- Build-time consistency across the directory is the main signal.
