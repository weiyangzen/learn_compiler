# Research: sources/linux/drivers/leds/blink/Makefile

## Purpose
This small Kbuild fragment maps blink LED controller configuration symbols to their object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_LEDS_BCM63138) += leds-bcm63138.o`
- `obj-$(CONFIG_LEDS_LGM) += leds-lgm-sso.o`

## Control Flow
The top-level LED Makefile always descends into this directory. Kbuild then emits the driver object for each enabled config symbol, either built-in or as a module according to the tristate value.

## Dependencies
All functional dependencies are carried by `blink/Kconfig`. This Makefile assumes those symbols are only enabled when required LED, GPIO, syscon, OF, architecture, and MMIO dependencies are present.

## Integration Points
The file connects `CONFIG_LEDS_BCM63138` and `CONFIG_LEDS_LGM` to their platform driver implementations. Module names in Kconfig help correspond to the generated object names.

## Risks
A mismatch between Kconfig symbols and object names would make a selectable driver fail to build or never link. Because the directory is always visited, empty selections must remain harmless.

## Test/Build Signals
Selecting `LEDS_BCM63138` or `LEDS_LGM` should produce the matching object during kernel builds. An allmodconfig-style build should catch missing object filenames or compile dependencies.
