# Research: sources/linux/drivers/cdx/cdx.h

## Purpose
This private header declares the CDX bus core entry points that controller-side code uses to publish controllers, buses, devices, and MSI domains. It also defines the `cdx_dev_params` payload used during device instantiation.

## Important APIs/data structures
- `struct cdx_dev_params`: carries controller pointer, parent device, PCI-like IDs, resource array, requestor IDs, revision/class, and MSI counts.
- `cdx_register_controller()` / `cdx_unregister_controller()`
- `cdx_device_add()`
- `cdx_bus_add()`
- `cdx_msi_domain_init()`

## Control flow
- Controller code fills `struct cdx_dev_params` from firmware/MCDI data and passes it to `cdx_device_add()`.
- Controllers call `cdx_register_controller()` once transport and firmware communication are ready; the bus core then triggers scanning.
- `cdx_bus_add()` is used before endpoint creation so discovered devices can be parented beneath a logical CDX bus device.

## Dependencies
- Includes `<linux/cdx/cdx_bus.h>` for public CDX core types such as `struct cdx_controller`.
- Relied on by controller implementation files under `drivers/cdx/controller`.

## Integration points
- This header is the main private contract between the generic bus core and the AMD/Xilinx controller implementation.
- `msi_dev_id` and `num_msi` fields tie device discovery to `cdx_msi.c`.

## Risks
- `cdx_dev_params` is a wide struct passed by convention; callers must initialize all relevant fields correctly because the bus core copies from it directly.
- The header comments reflect API intent but not lifetime rules; misuse of parent/controller pointers would fail only at runtime.

## Test/build signals
- Compile success across `cdx.c`, `cdx_msi.c`, and the controller subtree is the direct signal.
- Mismatches in struct layout or exported prototypes would surface immediately as compile or link errors.
