# Research: sources/linux/drivers/leds/leds-ip30.c

## Purpose
`leds-ip30.c` drives the system and fault LEDs on SGI Octane IP30 machines through memory-mapped platform resources.

## Important APIs/Data Structures
`struct ip30_led` embeds a LED class device and an `__iomem` register pointer. `ip30led_create()` maps one platform resource and registers a class device for either `white:power` or `red:fault`.

## Control Flow
Probe calls `ip30led_create()` twice, once for the system LED resource and once for the fault LED resource. Each LED maps its register with `devm_platform_ioremap_resource()`, initializes current brightness by reading the register, sets `max_brightness = 1`, and writes future brightness values directly with `writel()`.

## Dependencies
The driver depends on platform resources, MMIO helpers, SGI/IP30 platform device creation, and LED class APIs.

## Integration Points
It registers as platform driver `ip30-leds`. Resource index 0 is the system LED and index 1 is the fault LED. The object is built from `CONFIG_LEDS_IP30`.

## Risks
The driver assumes exactly two MMIO resources with one-bit LED semantics. It writes the raw `enum led_brightness` value to the register, so higher values would matter if max-brightness enforcement is bypassed.

## Test/Build Signals
Build signal: `CONFIG_LEDS_IP30` maps to `leds-ip30.o`. Tests should verify resource mapping for both LEDs, initial brightness reads, and one-bit writes to each register.
