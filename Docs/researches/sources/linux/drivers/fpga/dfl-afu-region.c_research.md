# Research: sources/linux/drivers/fpga/dfl-afu-region.c

## Purpose
- Implements AFU MMIO region bookkeeping for DFL port devices.
- Tracks AFU and STP MMIO windows so userspace can query them and map them through the AFU character device.

## Important APIs/Data Structures
- `struct dfl_afu_mmio_region` records index, flags, size, file offset, physical address, and list node.
- Public helpers initialize, add, destroy, and lookup regions by index or file offset.
- `afu->region_cur_offset`, `afu->num_regions`, and `afu->regions` are updated under `fdata->lock`.

## Control Flow
- Initialization sets up the AFU region list.
- Adding a region allocates device-managed state, rejects duplicate indexes, assigns the current file offset, appends the region to the list, and advances the current offset by page-aligned size.
- Lookup by index returns a copied region record for ioctl reporting.
- Lookup by offset finds the region that fully contains a requested mmap range.
- Destroy frees all device-managed region records during AFU teardown.

## Dependencies
- Depends on AFU private structures in `dfl-afu.h`, DFL feature-device private storage, list helpers, and `fdata->lock`.
- Consumed by `dfl-afu-main.c` subfeature init, region-info ioctl, and mmap path.

## Integration Points
- AFU and STP feature initializers register their MMIO windows through `afu_mmio_region_add()`.
- Userspace sees these regions through `DFL_FPGA_PORT_GET_REGION_INFO` and maps them by offset via `mmap`.

## Risks
- Region offset assignment is order-dependent; changing feature initialization order changes userspace-visible offsets.
- Containment checks must avoid overflow and permission confusion because they gate direct MMIO mapping.
- Duplicate region indexes are rejected, so feature enumeration must provide stable unique indexes.

## Test/Build Signals
- Build signal is successful linkage into `dfl-afu.o`.
- Runtime tests should verify region count, AFU/STP indexes, duplicate rejection, offset mapping, and failure for out-of-range mmap requests.
