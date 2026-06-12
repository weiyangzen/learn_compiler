# Research: sources/linux/drivers/perf/Makefile

## Purpose
This Makefile maps perf PMU Kconfig symbols to object files and subdirectories under `drivers/perf`. It is the build composition layer for CPU, uncore, memory-controller, interconnect, CXL, PCIe, and vendor PMU drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_ARM_CCI_PMU) += arm-cci.o` and similar entries build individual PMU drivers.
- Subdirectories are included for `CONFIG_HISI_PMU`, `CONFIG_ARM_CORESIGHT_PMU_ARCH_SYSTEM_PMU`, and `CONFIG_MESON_DDR_PMU`.
- Object selection mirrors symbols declared in `drivers/perf/Kconfig` and sourced Kconfig files.

## Control Flow
There is no runtime control flow. During kernel build, Kbuild expands each `obj-$(CONFIG_...)` assignment according to whether the symbol is built-in, modular, or disabled. Subdirectory entries delegate compilation to nested Makefiles.

## Dependencies
The file depends on Kconfig symbol names staying synchronized with the corresponding driver source files and subdirectory Kconfig files. It also relies on Kbuild's standard object aggregation semantics.

## Integration Points
This Makefile is the bridge from perf PMU configuration to compiled code. It integrates Amlogic through `amlogic/`, Hisilicon through `hisilicon/`, and Arm CSPMU through `arm_cspmu/`, while building most other drivers directly as objects.

## Risks
A missing Makefile entry makes a Kconfig option ineffective. A stale object filename breaks builds when a symbol is enabled. Subdirectory inclusion must match nested Makefile expectations, especially for composite objects like Amlogic's `meson_ddr_pmu_g12.o`.

## Test/Build Signals
Build tests should enable each touched Kconfig symbol and verify the expected object or subdirectory is compiled. `allmodconfig` and `COMPILE_TEST` builds are good broad signals for stale symbol/object mappings.
