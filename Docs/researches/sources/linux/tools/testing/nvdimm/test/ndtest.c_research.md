# Research: sources/linux/tools/testing/nvdimm/test/ndtest.c

## Purpose
`ndtest.c` implements a synthetic non-NFIT libnvdimm provider used to exercise NVDIMM bus, DIMM, label-area, region, and PAPR-style sysfs behavior without real firmware tables. It creates two platform-device instances: one with five PMEM DIMMs and interleaved PMEM regions, and one with a single IO namespace DIMM carrying PAPR health/status flags.

## Important APIs/Data Structures
- `struct ndtest_priv` holds the platform device, resource list, `nvdimm_bus_descriptor`, registered bus, selected `ndtest_config`, and synthetic DMA arrays.
- `struct ndtest_dimm`, `struct ndtest_region`, and `struct ndtest_mapping` come from `ndtest.h` and describe fake DIMMs, region layout, and interleave mappings.
- `bus_configs[]`, `dimm_group1[]`, `dimm_group2[]`, `bus0_regions[]`, and `bus1_regions[]` are the static topology model.
- `ndtest_ctl()` implements `ND_CMD_GET_CONFIG_SIZE`, `ND_CMD_GET_CONFIG_DATA`, and `ND_CMD_SET_CONFIG_DATA`, with per-DIMM `fail_cmd` and `fail_cmd_code` injection.
- `ndtest_alloc_resource()` records vmalloc-backed fake physical resources as `struct nfit_test_resource` so nfit-test wrappers can resolve mock mappings.
- Sysfs attributes expose test control and metadata: test DIMM `handle`, `fail_cmd`, `fail_cmd_code`; PAPR NVDIMM attributes such as `phys_id`, `flags`, `formats`, `format`, and region `range_index`.

## Control Flow
Module init calls NVDIMM watermark functions, installs wrapper lookup support with `nfit_test_setup(ndtest_resource_lookup, NULL)`, registers the test DIMM class, creates a genalloc pool, registers two platform devices, and finally registers `ndtest_driver`. Probe resolves the per-instance bus config, registers an NVDIMM bus, allocates DCR/label/DIMM DMA arrays, initializes DIMMs, and creates regions. DIMM initialization allocates label storage and fake DIMM/DCR resources, then registers each `nvdimm` and companion `test_dimmN` device. Region creation builds `nd_mapping_desc` and `nd_region_desc` values, derives an interleave-set cookie from the first mapped DIMM UUID, and calls `nvdimm_pmem_region_create()`. Exit unregisters devices, tears down nfit wrappers, destroys the gen_pool, and unregisters the DIMM class.

## Dependencies
The file depends on kernel platform-device, genalloc, vmalloc, libnvdimm, ndctl, seq_buf, PAPR SCM status constants, and mock mapping declarations from `nfit_test.h`. It also includes `watermark.h` to verify linkage against test versions of NVDIMM modules.

## Integration Points
The primary integration point is libnvdimm via `nvdimm_bus_register()`, `nvdimm_create()`, and `nvdimm_pmem_region_create()`. The mock resource list integrates with the nfit-test wrapper layer through `nfit_test_setup()` and `ndtest_resource_lookup()`. User-space tests can manipulate command failures through the `test_dimmN/fail_cmd` and `fail_cmd_code` attributes.

## Risks
Resource lifetime is split between devm actions, platform-device release, and global cleanup; bugs here can leak fake mappings or unregister devices in the wrong order. The fake physical address pool starts at `SZ_4G` and uses large alignment, so changes to sizing or NUM_DCR assumptions may break resource lookup. `NDTEST_MAX_MAPPING` bounds stack-allocated mapping descriptors, so new regions with more mappings must update that constant. The command emulation only supports label/config commands; callers expecting richer NFIT DSM behavior must use `nfit.c` instead.

## Test/Build Signals
Successful module load should print no probe errors and create two synthetic NVDIMM buses with expected DIMM and region attributes. Label command paths can be checked through libnvdimm namespace tooling, while failure injection should force configured command returns. Build signals include clean compilation of this module against libnvdimm and the presence of test watermark calls at init.
