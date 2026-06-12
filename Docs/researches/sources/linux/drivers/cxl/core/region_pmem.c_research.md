# Research: sources/linux/drivers/cxl/core/region_pmem.c

## Purpose
`region_pmem.c` builds the bridge between a committed PMEM-mode CXL region and the nvdimm subsystem. It snapshots endpoint-to-memdev mappings, creates a `cxl_pmem_region` device, holds memdev references for each mapping, and coordinates unregister ordering with the associated `cxl_nvdimm_bridge`.

## Important APIs/Data Structures
- `struct cxl_pmem_region`
- `struct cxl_pmem_region_mapping`
- `const struct device_type cxl_pmem_region_type`
- Exported helpers:
  - `is_cxl_pmem_region()`
  - `to_cxl_pmem_region()`
- Main entrypoint `devm_cxl_add_pmem_region()`
- Cleanup helpers:
  - `cxlr_pmem_unregister()`
  - `cxlr_release_nvdimm()`

## Control Flow
- `devm_cxl_add_pmem_region()` starts by calling `cxl_pmem_region_alloc()`.
- Allocation takes the region read lock, requires `CXL_CONFIG_COMMIT`, allocates a flex-array object sized for all region targets, and snapshots:
  - the HPA range,
  - the ordered endpoint mappings,
  - each target memdev reference,
  - each endpoint’s DPA start/size,
  - the common `cxl_nvdimm_bridge`.
- The bridge device is initialized as a child of the `cxl_region`, named `pmem_region%d`, and added to the `cxl` bus.
- Registration is two-phase:
  - a devm action is installed on the nvdimm bridge device so bridge teardown can unregister the pmem region safely under the bridge lock,
  - another devm action is installed on the parent `cxl_region` to eventually drop the bridge reference and release the bridge-owned action.
- Release walks all stored mappings and drops the retained memdev references before freeing the region object.

## Dependencies
- `region.c` for region state, target ordering, and `cxlr->cxl_nvb` / `cxlr->cxlr_pmem` ownership.
- NVDIMM bridge helpers such as `cxl_find_nvdimm_bridge()`.
- Kernel device locks and devm release actions for teardown ordering.

## Integration Points
- Invoked by `cxl_region_probe()` when a committed region is PMEM-mode.
- Bridges the CXL region model to the NVDIMM stack via `cxl_nvdimm_bridge`.
- Exposes mapping metadata to later PMEM/NVDIMM consumers through the `cxl_pmem_region` object.

## Risks
- Teardown ordering is the core complexity: the pmem bridge can disappear either because the region is removed or because the nvdimm bridge is in remove context.
- The code assumes all targets in a region share the same nvdimm bridge; comments note this follows from regions not spanning CXL roots.
- Snapshotting target layout at commit time means later topology mutation must tear down and rebuild the bridge rather than update it incrementally.

## Test/Build Signals
- Strong lifetime checks via `device_lock_assert()` and explicit reference puts in `cxl_pmem_region_release()`.
- Exports only the type-conversion helpers; the main functional signal is successful `pmem_region%d` device creation and clean removal under bridge teardown.
