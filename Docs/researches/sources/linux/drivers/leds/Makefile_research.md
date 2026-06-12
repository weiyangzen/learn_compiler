# Research: sources/linux/drivers/leds/Makefile

## Purpose
This Makefile maps LED subsystem Kconfig symbols to object files and subdirectories. It is the Kbuild integration layer for core LED classes, platform LED drivers, SPI LED drivers, userspace LED support, flash and RGB class drivers, triggers, blink drivers, and Simatic LED drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_NEW_LEDS)` builds `led-core.o`.
- `obj-$(CONFIG_LEDS_CLASS)`, `obj-$(CONFIG_LEDS_CLASS_FLASH)`, and `obj-$(CONFIG_LEDS_CLASS_MULTICOLOR)` build class implementations.
- Driver mappings such as `obj-$(CONFIG_LEDS_BCM6328) += leds-bcm6328.o` connect Kconfig selections to object files.
- Subdirectory entries include `flash/`, `rgb/`, `trigger/`, `blink/`, and `simatic/`.

## Control Flow
Kbuild evaluates each `obj-*` assignment after configuration. Core objects are emitted first, followed by sorted platform drivers, ExpressWire support, SPI drivers, userspace LED support, and subdirectories. `blink/` and `simatic/` are always descended through `obj-y`, while `flash/`, `rgb/`, and `trigger/` are gated by their class symbols.

## Dependencies
This file relies on Kconfig to make symbols valid. It assumes `LEDS_CLASS_FLASH` is the gate for flash subdirectory builds and `LEDS_CLASS_MULTICOLOR` is the gate for RGB subdirectory builds. Per-driver bus and parent dependencies are not repeated here.

## Integration Points
The object list integrates selected LED code into built-in kernel images or modules. Subdirectory inclusion connects this top-level LED directory to the flash, RGB, trigger, blink, and Simatic Kbuild fragments.

## Risks
Missing or misspelled symbol-to-object mappings silently prevent selected drivers from building. The sorted platform driver block can be easy to disturb when adding entries. Always-descended subdirectories must remain safe when none of their internal symbols are selected.

## Test/Build Signals
Expected signals are Kbuild object inclusion for selected config symbols and successful allmodconfig/allyesconfig coverage. Selecting `LEDS_CLASS_FLASH` should descend into `drivers/leds/flash/`; selecting blink driver symbols should build objects through `drivers/leds/blink/Makefile`.
