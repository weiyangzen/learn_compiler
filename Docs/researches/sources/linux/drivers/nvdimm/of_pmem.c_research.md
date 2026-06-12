# Research: sources/linux/drivers/nvdimm/of_pmem.c

## Purpose
`of_pmem.c` registers Device Tree described persistent or volatile memory ranges as libnvdimm buses and regions.

## Important APIs/Data Structures
- `struct of_pmem_private` stores an `nvdimm_bus_descriptor` and the registered `nvdimm_bus`.
- `of_pmem_region_probe()` creates the bus and one region per platform resource.
- `of_pmem_region_remove()` unregisters the bus.
- The OF match table accepts `"pmem-region"` and `"pmem-region-v2"`.

## Control Flow
Probe requires an OF node, allocates private state, initializes a bus descriptor with provider name, module, and OF node, then calls `nvdimm_bus_register()`. It reads the `volatile` property to choose `nvdimm_volatile_region_create()` or `nvdimm_pmem_region_create()`. Each platform resource becomes an `nd_region_desc` with NUMA metadata, the resource pointer, OF node, and pagemap flag.

## Dependencies
The driver depends on OF platform matching, platform resources, libnvdimm bus/region creation, and NVDIMM region flags such as `ND_REGION_PAGEMAP` and `ND_REGION_PERSIST_MEMCTRL`.

## Integration Points
It is a platform driver named `of_pmem`. Created regions are later probed by the generic NVDIMM region and pmem namespace drivers. Device Tree authors integrate it by declaring compatible pmem-region nodes with memory resources.

## Risks
Registration failures are per-resource warnings after the bus is created, so partial region discovery is possible. The driver assumes libnvdimm copies stack `nd_region_desc` data. Incorrect `volatile` properties change the namespace type and persistence semantics.

## Test/Build Signals
Build coverage comes from OF and libnvdimm configurations. Runtime signals include platform-device binding, bus creation, region devices under the NVDIMM bus, and warnings for resources that fail registration.
