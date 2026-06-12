# Research: sources/linux/drivers/video/backlight/ep93xx_bl.c

## Purpose
`ep93xx_bl.c` drives the Cirrus EP93xx LCD PWM brightness output named BRIGHT. It exposes the memory-mapped PWM count/duty register as a raw backlight.

## Important APIs/Data Structures
`struct ep93xxbl` stores an MMIO pointer and cached brightness. `ep93xxbl_ops` implement `update_status` and `get_brightness`. The hardware write packs brightness in the upper byte and a fixed count value in the lower byte.

## Control Flow
Probe allocates state, gets the first memory resource, maps it with `devm_ioremap()`, registers a raw backlight, sets default brightness to 128, and writes the initial register value. Suspend writes brightness zero; resume calls `backlight_update_status()` to restore the requested brightness.

## Dependencies
It uses platform resources, MMIO helpers, the backlight core, and PM sleep helpers.

## Integration Points
Board/platform code must provide an `IORESOURCE_MEM` range for the shared LCD register block. The driver registers as `platform:ep93xx-bl`.

## Risks
The code intentionally does not request the memory region because it shares register space with the framebuffer driver. That avoids `-EBUSY` but leaves ownership implicit. `get_brightness()` is cache-only, and there is no locking around MMIO writes.

## Test/Build Signals
Build signals are availability of EP93xx platform resources and backlight APIs. Runtime checks are successful MMIO mapping, `/sys/class/backlight/ep93xx-bl`, default register programming, and suspend/resume restoring brightness.
