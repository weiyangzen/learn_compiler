# Research: sources/linux/drivers/perf/hisilicon/Kconfig

## Purpose
This Kconfig file defines build-time configuration symbols for HiSilicon perf PMU drivers: shared SoC uncore PMUs, HiSilicon PCIe PMU RCiEP devices, and HNS3 PMU RCiEP devices.

## Important APIs/data structures
- `CONFIG_HISI_PMU` is a tristate for HiSilicon SoC uncore PMU drivers and depends on `ARM64 && ACPI`.
- `CONFIG_HISI_PCIE_PMU` is a tristate for the HiSilicon PCIe perf PMU and depends on `PCI && ARM64`.
- `CONFIG_HNS3_PMU` is a tristate for HNS3 PMU devices and depends on `PCI` plus `ARM64 || COMPILE_TEST`.

## Control flow
There is no runtime control flow. The file gates which objects the HiSilicon perf Makefile can build and documents each PMU family's intended monitoring role.

## Dependencies
The uncore PMU family requires ARM64 ACPI platform enumeration. The PCIe and HNS3 PMUs require PCI support, with HNS3 also allowing compile-test builds outside ARM64.

## Integration points
`sources/linux/drivers/perf/hisilicon/Makefile` consumes these symbols to build the common uncore helper and individual PMU drivers, `hisi_pcie_pmu.o`, and `hns3_pmu.o`.

## Risks
- `CONFIG_HISI_PMU` selects many uncore PMU objects as a group, so one broken source can break the whole uncore driver family.
- `CONFIG_HISI_PCIE_PMU` does not depend on ACPI, matching its PCI-device binding path.
- Dependency mismatches between this file and object-level code can surface as missing symbols only in specific architecture/config combinations.

## Test/build signals
Useful build signals are `CONFIG_HISI_PMU=m/y` compiling all listed uncore PMU objects, `CONFIG_HISI_PCIE_PMU=m/y` compiling `hisi_pcie_pmu.o`, and `CONFIG_HNS3_PMU=m/y` compiling HNS3 PMU support. ARM64 ACPI and ARM64 PCI configurations should both be covered.
