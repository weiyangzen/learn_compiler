# Research: sources/linux/drivers/dax/bus.h

## Purpose

This header is the public DAX bus interface used by DAX frontend drivers. It defines the bus-level resource flags, the data passed into `devm_create_dev_dax()`, the DAX driver wrapper type, and selected HMEM coordination helpers.

## Important APIs/Data Structures

- `IORESOURCE_DAX_STATIC` and `IORESOURCE_DAX_KMEM` are the key resource flags that distinguish fixed ranges from System-RAM-capable ranges.
- `struct dev_dax_data` packages the region, pgmap, initial size/id, and `memmap_on_memory` setting used when creating a `dev_dax`.
- `struct dax_device_driver` wraps a `struct device_driver` with DAX-specific `probe`, `remove`, `type`, and dynamic-id matching state.
- Exported helpers include `alloc_dax_region()`, `devm_create_dev_dax()`, `__dax_driver_register()`, `dax_driver_unregister()`, `kill_dev_dax()`, and `static_dev_dax()`.
- `struct hmem_platform_device` and `dax_hmem_flush_work()` provide the small amount of HMEM-specific cross-file coordination exposed to other DAX code.

## Control Flow

This header defines, but does not run, the common DAX flow: a parent driver allocates a dax region, creates one or more `dev_dax` instances, then registers a `dax_device_driver` whose `probe` receives those instances once the DAX bus matches on type or explicit id.

## Dependencies

- Generic device, platform-device, range, and workqueue infrastructure.

## Integration Points

- Consumed by every source file in `drivers/dax/` that creates or binds `dev_dax` instances.
- The HMEM pieces are specifically used by `drivers/dax/hmem/*` and by `drivers/dax/cxl.c`.

## Risks

- Frontend drivers depend on these flags and structures having stable semantics; changing them has cross-driver impact.
- The DAX driver type enum gates binding behavior, so mistakes here can cause `device_dax`, `fsdev_dax`, and `dax_kmem` to bind the wrong instances.

## Test/Build Signals

- Build signal: all DAX frontend drivers and the bus core compile against the same `struct dev_dax_data` and `struct dax_device_driver` definitions.
- Runtime signal: correct driver binding by type and successful `devm_create_dev_dax()` consumers confirm the interface contract.

