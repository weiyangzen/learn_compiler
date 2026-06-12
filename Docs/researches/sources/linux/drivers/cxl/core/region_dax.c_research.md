# Research: sources/linux/drivers/cxl/core/region_dax.c

## Purpose
`region_dax.c` provides the lightweight bridge device that represents a committed RAM-backed CXL region as a `cxl_dax_region` child on the `cxl` bus. It does not manage DAX mappings itself; instead it exposes the region to the rest of the stack with a dedicated device type and lifecycle hooks.

## Important APIs/Data Structures
- `struct cxl_dax_region`
- `const struct device_type cxl_dax_region_type`
- Exported helper `to_cxl_dax_region()`
- Main constructor `devm_cxl_add_dax_region()`
- Internal helpers:
  - `cxl_dax_region_alloc()`
  - `cxl_dax_region_release()`
  - devm cleanup callback `cxlr_dax_unregister()`

## Control Flow
- `devm_cxl_add_dax_region()` is called from `region.c` only after the parent region probe decides the committed region is RAM-backed and manageable by CXL.
- `cxl_dax_region_alloc()` takes a read lock on `cxl_rwsem.region`, verifies the region is in `CXL_CONFIG_COMMIT`, allocates the bridge object, snapshots the HPA range from `params.res`, initializes the child device, and sets its parent to the owning `cxl_region`.
- The device is named `dax_region%d`, added with `device_add()`, and paired with a devm unregister action on the parent region device.
- Release is trivial: `cxl_dax_region_release()` frees the bridge object.

## Dependencies
- `core.h`, `cxl.h`, `cxlmem.h` for region types and bus definitions.
- Region state from `region.c`, especially `cxl_rwsem.region` and `CXL_CONFIG_COMMIT`.
- Kernel device model and devm action helpers.

## Integration Points
- Called exclusively by `cxl_region_probe()` in `region.c`.
- Exposes `cxl_dax_region_type` on the shared `cxl_bus_type`, so separate DAX or devmem consumers can bind above it.
- Reuses `cxl_base_attribute_group` from `port.c` to expose generic CXL device metadata in sysfs.

## Risks
- Very small file, but it assumes the parent region resource is stable at allocation time; region state regressions after creation are handled elsewhere.
- If the parent region leaves `COMMIT` concurrently, the allocation path relies on the shared region lock for consistency.
- No extra validation is performed for resource overlap or RAM-online status; that policy is owned by `region.c`.

## Test/Build Signals
- Device-type definition and `to_cxl_dax_region()` export are the main compile-time contract.
- Runtime verification is simple: successful creation of `dax_region%d` child devices under committed RAM regions.
