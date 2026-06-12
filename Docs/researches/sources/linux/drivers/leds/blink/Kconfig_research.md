# Research: sources/linux/drivers/leds/blink/Kconfig

## Purpose
This file defines configuration symbols for LED blink controller drivers under `drivers/leds/blink`. The listed drivers cover Broadcom BCM63138-family LED controllers and Intel Lightning Mountain SSO LED/GPIO hardware.

## Important APIs/Data Structures
- `LEDS_BCM63138` is a tristate option for the Broadcom BCM63138 LED controller.
- `LEDS_LGM` is a tristate option for Intel LGM Serial Shift Output LED support.
- Dependencies encode required frameworks: `LEDS_CLASS`, `HAS_IOMEM`, `OF`, architecture or `COMPILE_TEST`, `GPIOLIB`, and `MFD_SYSCON`.

## Control Flow
Kconfig presents each driver option when dependencies are satisfied. `LEDS_BCM63138` defaults to `ARCH_BCMBCA`, while `LEDS_LGM` is opt-in. The selected symbols are consumed by the sibling Makefile to build driver objects.

## Dependencies
`LEDS_BCM63138` requires the LED class, MMIO support, device tree, and Broadcom-related architecture support or compile testing. `LEDS_LGM` requires x86 or compile testing plus GPIO, LED class, syscon, and device tree support.

## Integration Points
The symbols integrate with `drivers/leds/blink/Makefile`, platform driver probe paths, and device-tree compatible strings in the corresponding C files. They sit below the top-level LED Makefile, which always descends into the blink subdirectory.

## Risks
Under-specified dependencies can allow builds without syscon, GPIO, OF, or MMIO primitives required by the drivers. Overly narrow architecture gates can hide compile coverage. The help text documents module names that should match generated objects.

## Test/Build Signals
Build signals are direct: enabling `CONFIG_LEDS_BCM63138=m/y` should build `leds-bcm63138.o`, and enabling `CONFIG_LEDS_LGM=m/y` should build `leds-lgm-sso.o`.
