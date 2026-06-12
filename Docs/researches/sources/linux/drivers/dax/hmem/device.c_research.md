# Research: sources/linux/drivers/dax/hmem/device.c

## Purpose

This file maintains the global registry of active HMEM soft-reserved resources. It discovers soft-reserved memory ranges at boot, stores them in a private resource tree, and exposes a walker API used later by the HMEM platform drivers to create devdax devices.

## Important APIs/Data Structures

- `walk_hmem_resources()` is the exported iteration API.
- `hmem_register_resource()` and `__hmem_register_resource()` add a soft-reserved range to the internal `hmem_active` resource tree.
- `struct hmem_platform_device hmem_platform` is the synthetic platform device used to trigger later HMEM processing.
- The `disable` module parameter (`nohmem`) suppresses registration entirely.

## Control Flow

- `device_initcall(hmem_init)` walks all soft-reserved resources with `walk_soft_reserve_res()` and registers each one through `hmem_register_one()`.
- Resource registration inserts the range into the private `hmem_active` tree and, on the first successful insertion, registers the synthetic `hmem_platform` device.
- Later, `walk_hmem_resources()` lets `hmem.c` scan the accumulated ranges and decide whether to create `hmem` or CXL-backed devdax devices.

## Dependencies

- Platform-device support, iomem/memregion helpers, NUMA helpers, and DAX bus declarations from `../bus.h`.

## Integration Points

- `drivers/dax/hmem/hmem.c` is the direct consumer of the registry and walker API.
- Soft-reserved platform memory is the source input; CXL-aware logic later decides whether some ranges should instead be deferred to CXL.

## Risks

- This file is intentionally global and stateful. Duplicate resource registration or failure to serialize `hmem_active` access would confuse later walkers.
- The synthetic platform device is only registered once; if that registration fails, later HMEM probing has no trigger point.

## Test/Build Signals

- Build signal: the file is always built under `drivers/dax/hmem/` and exports `walk_hmem_resources()`.
- Runtime signal: detection of soft-reserved ranges and registration of the `hmem_platform` device indicate that the fallback HMEM discovery layer is active.

