# Research: sources/linux/arch/powerpc/include/asm/macio.h

## Purpose
Defines the Apple MacIO bus, device, and driver abstractions used on PowerPC Mac hardware. It wraps MacIO ASIC children as `platform_device` instances while preserving MacIO-specific resource and mediabay context.

## Important APIs/Data Structures
Important structures are `struct macio_bus`, `struct macio_dev`, and `struct macio_driver`. Public APIs include reference helpers `macio_dev_get/put`, resource helpers `macio_request_resource(s)` and `macio_release_resource(s)`, `macio_enable_devres()`, driver registration helpers, and many small accessors such as `macio_resource_len()`, `macio_irq()`, and `macio_get_of_node()`.

## Control Flow
Runtime flow typically starts with a discovered MacIO bus, then devices are wrapped in `macio_dev`, a `macio_driver` probes matching OF nodes, requests resources, and uses the inline accessors for IRQ/resource bookkeeping. The header also supports mediabay event callbacks when that config is enabled.

## Dependencies
Dependencies include OF/platform-device support, PCI support on some systems, generic resource accounting, and optional PMAC mediabay integration.

## Integration Points
The header integrates Apple-specific platform enumeration with generic Linux driver infrastructure. It is also the type bridge used by MacIO child drivers for resources, PM, suspend/resume, and optional mediabay notifications.

## Risks
Risk lies in mixed abstraction layers: `macio_dev` owns both generic platform-device state and MacIO-specific resource arrays, so callers must not bypass the helper expectations. Incorrect resource counting or assuming PCI presence on non-PCI systems are the most obvious hazards.

## Test/Build Signals
Build signals come from PMAC/MacIO platform builds and drivers that include the header. Runtime validation should cover driver registration/probing, resource acquisition/release, and mediabay-capable devices when enabled.
