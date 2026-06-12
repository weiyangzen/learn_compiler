# Research: sources/linux/drivers/nvdimm/Kconfig

## Purpose
This Kconfig file defines the libnvdimm feature set: generic NVDIMM bus support, persistent memory block devices, BTT sector translation, PFN/device-page metadata, DAX namespace support, device-tree and RAM carveout persistent memory, key/security support, KMSAN compatibility, and test-build options.

## Important APIs/data structures
The root symbol is `LIBNVDIMM`, a tristate menuconfig depending on `PHYS_ADDR_T_64BIT`, `HAS_IOMEM`, and `BLK_DEV`, and selecting `MEMREGION`. Nested symbols include `BLK_DEV_PMEM`, `ND_CLAIM`, `ND_BTT`, `BTT`, `ND_PFN`, `NVDIMM_PFN`, `NVDIMM_DAX`, `OF_PMEM`, `RAMDAX`, `NVDIMM_KEYS`, `NVDIMM_KMSAN`, `NVDIMM_TEST_BUILD`, and `NVDIMM_SECURITY_TEST`.

## Control flow
Kconfig does not execute runtime control flow. It constrains which NVDIMM objects are built and which features are available. Defaults select common libnvdimm capabilities, while dependencies such as `ZONE_DEVICE`, `OF`, `COMPILE_TEST`, `ENCRYPTED_KEYS`, `KMSAN`, and module-only test infrastructure shape feature availability.

## Dependencies
The options depend on core block, memory-management, DAX, device-tree, encrypted-key, and test-build infrastructure. Several symbols select `ND_CLAIM` because they provide namespace personalities that claim NVDIMM namespaces.

## Integration points
The sibling Makefile consumes these symbols to build `libnvdimm.o`, `nd_pmem.o`, `nd_btt.o`, `nd_e820.o`, `of_pmem.o`, `virtio_pmem.o`, `ramdax.o`, and selected libnvdimm component objects such as `badrange.o`, `claim.o`, `pfn_devs.o`, `dax_devs.o`, and `security.o`.

## Risks
Configuration choices influence persistent-memory namespace behavior and metadata layout. The `NVDIMM_KMSAN` help explicitly warns about increased `struct page` metadata causing persistent capacity reservation differences. Test-build options are compile coverage only and are not functional unit-test execution.

## Test/build signals
Build signals are selected objects from `drivers/nvdimm/Makefile`. Runtime feature signals include `/dev/pmemX` for PMEM, BTT or PFN namespace personalities when enabled, DAX devices for NVDIMM DAX, and test infrastructure objects only when the test-build symbol is enabled as a module.
