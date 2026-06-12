# Research: sources/linux/drivers/perf/hisilicon/Makefile

## Purpose
This Makefile maps HiSilicon perf PMU Kconfig symbols to the object files built for the common uncore PMU framework, individual uncore PMU blocks, PCIe PMU support, and HNS3 PMU support.

## Important APIs/data structures
- `obj-$(CONFIG_HISI_PMU)` builds `hisi_uncore_pmu.o` plus L3C, HHA, DDRC, SLLC, PA, CPA, UC, NoC, and MN uncore PMU drivers.
- `obj-$(CONFIG_HISI_PCIE_PMU)` builds `hisi_pcie_pmu.o`.
- `obj-$(CONFIG_HNS3_PMU)` builds `hns3_pmu.o`.

## Control flow
The kernel build system evaluates the three configuration symbols and includes the associated object lists. `CONFIG_HISI_PMU` is coarse-grained and pulls the shared helper together with all supported uncore hardware-specific drivers.

## Dependencies
Dependencies are declared in `Kconfig`; this file assumes those symbols are valid. The uncore-specific objects depend on the common `hisi_uncore_pmu.o` object for shared perf PMU lifecycle, IRQ, event allocation, sysfs helper macros, and CPU hotplug callbacks.

## Integration points
The file is consumed by the parent perf drivers build. It integrates every HiSilicon uncore C file into a single Kconfig-controlled family while keeping PCIe and HNS3 PMUs independently selectable.

## Risks
- Because all uncore PMU variants are tied to `CONFIG_HISI_PMU`, compile failures in less common blocks affect all users enabling the family.
- Adding a new uncore PMU requires updating this Makefile and likely the matching Kconfig/help text.
- Removing or renaming `hisi_uncore_pmu.o` would break all uncore PMU objects that import the `HISI_PMU` namespace.

## Test/build signals
The primary signal is object inclusion under each config. A `CONFIG_HISI_PMU=m` build should produce modules or built-ins for the shared uncore helper and every listed uncore block; `CONFIG_HISI_PCIE_PMU=m` should produce `hisi_pcie_pmu`; `CONFIG_HNS3_PMU=m` should produce `hns3_pmu`.
