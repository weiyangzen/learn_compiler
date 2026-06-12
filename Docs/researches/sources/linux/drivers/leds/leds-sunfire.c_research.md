# Research: sources/linux/drivers/leds/leds-sunfire.c

## Purpose
This SPARC platform driver exposes LEDs on Sun Fire clockboard and FHC boards as LED class devices.

## Important APIs/Data Structures
`struct sunfire_led` wraps a `led_classdev` and MMIO/UPA register pointer. `struct led_type` describes each LED name, brightness setter, and optional default trigger. `struct sunfire_drvdata` holds three LEDs per board. Register access uses `upa_readb()`, `upa_writeb()`, `upa_readl()`, and `upa_writel()`.

## Control Flow
Module init registers two platform drivers: `sunfire-clockboard-leds` and `sunfire-fhc-leds`. Their probes call `sunfire_led_generic_probe()`, which validates one resource, allocates three LEDs, assigns register address, names, initial brightness, set handlers, and registers each LED. Set handlers update the appropriate bit in clockboard or FHC control registers, with left LEDs using inverted polarity. Remove unregisters the three LEDs.

## Dependencies
The driver depends on SPARC FHC/UPA architecture headers, platform devices, LED class, and memory-mapped resource data supplied by platform code.

## Integration Points
Platform devices identify clockboard versus FHC resources. The right LED on both board types defaults to the heartbeat trigger. User space interacts through fixed LED names.

## Risks
The resource start is cast directly to `void __iomem *`; mapping is assumed to be handled by platform firmware or architecture code. There is no locking around read-modify-write register updates. Registration is manual, so partial probe failure must unregister prior LEDs.

## Test/Build Signals
Build coverage is SPARC-specific. Runtime validation should check three LEDs per board, bit polarity for left/middle/right LEDs, heartbeat trigger attachment, and clean unregister on remove.
