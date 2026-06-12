# Research: sources/linux/drivers/cxl/pmem.c

## Purpose

This file integrates CXL persistent-memory features with libnvdimm. It creates the nvdimm bridge, exposes each PMEM-capable memdev as an `nvdimm`, implements label-storage commands, tracks dirty shutdown state, and assembles CXL persistent regions into libnvdimm PMEM regions.

## Important APIs/Data Structures

- `devm_cxl_add_nvdimm_bridge()` is the exported bridge-construction helper.
- `cxl_nvdimm_probe()` binds a CXL nvdimm device and creates the libnvdimm object via `__nvdimm_create()`.
- `cxl_pmem_get_config_size()`, `cxl_pmem_get_config_data()`, and `cxl_pmem_set_config_data()` implement label-storage-area access over the CXL mailbox.
- `cxl_nvdimm_bridge_probe()` registers the `nvdimm_bus`, and `cxl_pmem_region_probe()` creates the final libnvdimm PMEM region with interleave metadata.
- The file registers three CXL drivers: `cxl_nvdimm_bridge_driver`, `cxl_nvdimm_driver`, and `cxl_pmem_region_driver`.

## Control Flow

- Module init marks selected mailbox commands as exclusive, then registers the bridge, nvdimm, and PMEM-region drivers.
- On memdev-side bind, `cxl_nvdimm_probe()` takes exclusive command ownership, arms dirty-shutdown tracking, configures supported ndctl commands, and creates the `nvdimm` object.
- The bridge path registers a `nvdimm_bus` whose `ndctl` callback funnels label-related operations back to `cxl_pmem_nvdimm_ctl()`.
- Region probe reserves the PMEM iomem range, builds mapping descriptors from each contributing memdev, computes an interleave-set cookie, and calls `nvdimm_pmem_region_create()` to publish the region to libnvdimm.
- Cleanup uses devm actions to delete nvdimm objects, unregister buses, and release PMEM resources.

## Dependencies

- Libnvdimm, ndctl, nd-region, async work, and iomem resource management.
- CXL memdev state and topology from `cxlmem.h` and `cxl.h`.

## Integration Points

- Consumes PMEM-capable memdevs created by `pci.c` and attached by `mem.c`.
- Exposes `nvdimm` devices and `nvdimm_bus` objects that user space manages through libnvdimm/ndctl.
- Delegates security operations to `security.c` through the shared `cxl_security_ops` pointer.

## Risks

- Label-storage access is serialized through mailbox commands that are also used by other features; the exclusive-command bitmap is essential to prevent conflicting management traffic.
- Region creation depends on every contributing memdev having a valid serial number and bound `nvdimm`; partial topology readiness causes hard failures.
- Dirty-shutdown tracking mixes GPF setup, health queries, and platform-specific support detection, so error handling is easy to get wrong.

## Test/Build Signals

- Build signal: the file must compile against libnvdimm interfaces and register all three CXL device ids successfully.
- Runtime signal: presence of `nvdimm` devices, working ndctl label commands, and successful `nvdimm_pmem_region_create()` for CXL persistent regions show the integration is functioning.

