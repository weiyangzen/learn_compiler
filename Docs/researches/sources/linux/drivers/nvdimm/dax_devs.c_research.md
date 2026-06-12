# Research: sources/linux/drivers/nvdimm/dax_devs.c

## Purpose

This file implements the `nd_dax` personality device. It allocates DAX seed/probed devices, reuses PFN device initialization and attributes, attaches namespaces that advertise DAX claim classes, and validates the backing PFN/DAX info block before registration.

## Important APIs/Data Structures

- `struct nd_dax` embeds `struct nd_pfn`, so DAX shares PFN metadata handling and sysfs attribute groups.
- `to_nd_dax()` converts a device to its DAX container and validates the device type.
- `nd_dax_alloc()` assigns a region DAX ID and names devices as `dax<region>.<id>`.
- `nd_dax_create()` creates an unconfigured DAX seed for memory regions.
- `nd_dax_probe()` creates a DAX holder for a namespace and validates it with `nd_pfn_validate(..., DAX_SIG)`.

## Control Flow

- Seed creation checks that the parent region is memory-capable, allocates `nd_dax`, initializes the embedded PFN device through `nd_pfn_devinit()`, and registers it.
- Probe rejects `force_raw` namespaces and claim classes other than none or DAX.
- Probe allocates a DAX device under the bus lock, attaches it to the namespace through PFN initialization, allocates a PFN superblock buffer, validates DAX metadata, and registers or unwinds the device.
- Release detaches the namespace, frees the region DAX ID, releases the embedded PFN UUID, and frees `nd_dax`.

## Dependencies

- Depends on PFN helpers and attributes from PFN code via `pfn.h` and shared declarations in `nd.h`.
- Uses namespace claim helpers from `claim.c`.
- Uses region type checks and ID allocation fields defined in `struct nd_region`.
- Uses `nd_device_register()` from the bus layer for async registration.

## Integration Points

- `namespace_devs.c` creates DAX seeds and reports DAX mode/holder state.
- `claim.c` treats DAX as a PFN-like device through `to_nd_pfn_safe()`.
- The NVDIMM bus matches this as `ND_DEVICE_DAX_PMEM`.

## Risks

- Because DAX shares PFN attributes, device-to-container conversion must use `to_nd_pfn_safe()` in shared PFN/DAX paths.
- Failed probe must detach the namespace and drop the device reference to avoid leaving a namespace claimed by an unregistered DAX device.
- DAX only applies to memory regions; seed creation on non-memory regions returns no device.

## Test/Build Signals

- Build requires `CONFIG_NVDIMM_DAX` plus PFN support paths to provide `nd_pfn_devinit()`, `nd_pfn_validate()`, and `nd_pfn_attribute_groups`.
- Probe tests should cover `force_raw`, wrong claim class, invalid DAX signature, and successful DAX registration.
- Runtime signal is a `dax<region>.<id>` device with PFN-style attributes and namespace holder mode `dax`.
