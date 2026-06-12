# Research: sources/linux/drivers/nvdimm/ramdax.c

## Purpose
`ramdax.c` registers legacy e820 type-12 memory or OF `pmem-region` resources as label-capable NVDIMM devices backed by RAM-like persistent-memory ranges.

## Important APIs/Data Structures
- `struct ramdax_dimm` stores the created `nvdimm` and a remapped label area.
- `ramdax_register_dimm()` creates an NVDIMM with label commands.
- `ramdax_register_region()` creates a one-mapping pmem region using an artificial interleave set.
- `ramdax_ctl()` routes NVDIMM label-area commands.

## Control Flow
Probe registers an NVDIMM bus, then either walks OF platform resources or legacy persistent-memory resources. Each resource reserves the last 128 KiB as a label area, registers an NVDIMM advertising config-data commands, and creates a pmem region for the remaining capacity. Label command handlers bounds-check offsets and lengths before copying to or from the remapped label area.

## Dependencies
The file depends on platform devices, OF matching, legacy `walk_iomem_res_desc()`, memremap, libnvdimm bus/DIMM/region APIs, NUMA helpers, and ndctl command structures.

## Integration Points
It bridges firmware/resource-described RAM persistent memory into libnvdimm so standard namespace, label, and pmem drivers can operate on it. It shares `"pmem-region"` OF compatibility with other pmem-region code but provides label emulation.

## Risks
The last 128 KiB of each resource is reserved for labels, so small or malformed resources can lose all usable capacity. The OF error path contains a FIXME about unregistering already registered DIMMs after partial failure. Label storage is simple memory copy into mapped RAM, so persistence depends entirely on the backing platform semantics.

## Test/Build Signals
Signals include platform binding as `ramdax`, successful NVDIMM bus and region creation, `ndctl` label get/set commands, namespace creation from e820 or OF resources, and partial-resource failure logs.
