# Research: sources/linux/tools/testing/nvdimm/test/ndtest.h

## Purpose
`ndtest.h` defines the private data model shared by the non-NFIT NVDIMM test provider. It is the schema used by `ndtest.c` to describe fake buses, DIMMs, mappings, regions, and per-instance state.

## Important APIs/Data Structures
- `struct ndtest_priv` is the per-platform-device container. It embeds `struct platform_device`, tracks a resource list, stores the NVDIMM bus descriptor and registered bus, points at an `ndtest_config`, and owns fake DMA arrays for DCR, label, and DIMM memory.
- `struct ndtest_blk_mmio` models BLK-style MMIO metadata, although the listed `ndtest.c` path primarily exercises PMEM/IO namespace behavior.
- `struct ndtest_dimm` stores the test DIMM's device objects, label area, address, flags, handle, physical ID, format count, failure-injection state, and optional MMIO/BLK region pointers.
- `struct ndtest_mapping` maps a region slice to a DIMM index, position, start, and size.
- `struct ndtest_region` stores a registered `nd_region`, mapping array, region size/type, mapping count, and PAPR range index.
- `struct ndtest_config` groups DIMMs and regions for one synthetic bus.

## Control Flow
This header does not execute logic. Its structures are populated by static initializers in `ndtest.c`, then consumed during bus registration, DIMM initialization, resource allocation, and region creation. The `dimm_start` and `dimm_count` fields let multiple bus configs share globally numbered DIMM IDs while keeping per-bus arrays compact.

## Dependencies
The header includes `linux/platform_device.h` and `linux/libnvdimm.h`, so consumers get platform-device and libnvdimm type declarations. It forward-declares `struct ndtest_config` before embedding a pointer in `struct ndtest_priv`.

## Integration Points
The structures bridge test topology data to libnvdimm APIs. `ndtest_dimm.nvdimm` and `ndtest_region.region` store handles returned by libnvdimm creation functions, while `ndtest_priv.bus_desc` carries the provider's command callback. The fake DMA arrays integrate with the resource lookup/wrapper mechanism declared in `nfit_test.h`.

## Risks
Several fields are tightly coupled to static topology assumptions in `ndtest.c`, especially array sizes such as `NUM_DCR` and mapping counts. `ndtest_dimm.size` is `unsigned int`, so very large synthetic DIMM sizes would require widening. The presence of BLK fields can suggest broader support than the current non-NFIT implementation actually exercises.

## Test/Build Signals
Build failures in this header generally show up as type mismatches in `ndtest.c` or missing libnvdimm/platform includes. Runtime validation comes indirectly from successful registration of the fake buses, DIMMs, and regions using the structures defined here.
