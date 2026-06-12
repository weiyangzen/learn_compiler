# Research: sources/linux/drivers/video/fbdev/via/via-gpio.h

## Purpose
`via-gpio.h` is the tiny public header for the VIA fbdev GPIO platform driver.

## Important APIs/Data Structures
It declares `viafb_gpio_init()` and `viafb_gpio_exit()`, which register and unregister the `viafb-gpio` platform driver implemented in `via-gpio.c`.

## Control Flow
The header has no executable flow. `via-core.c` uses these calls during module init and exit around PCI driver registration.

## Dependencies
It has no explicit includes and assumes callers include any needed Linux types themselves.

## Integration Points
This is the boundary between the core module and the GPIO subdevice. It keeps `via-core.c` independent of GPIO implementation details.

## Risks
The narrow header is low risk, but missing prototypes here would lead to implicit-declaration or linkage problems when the core driver initializes GPIO support.

## Test/Build Signals
Build success confirms the core can find GPIO init/exit declarations and definitions. Runtime validation comes from seeing the `via-gpio` platform driver bind when `via-core.c` creates the subdevice.
