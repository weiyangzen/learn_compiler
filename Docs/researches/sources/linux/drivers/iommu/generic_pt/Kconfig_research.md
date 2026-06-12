# Research: sources/linux/drivers/iommu/generic_pt/Kconfig

## Purpose
This Kconfig file introduces the generic radix page-table framework and the generic IOMMU page-table implementation, then exposes selectable format backends for AMDv1, Intel VT-d second-stage, RISC-V 64-bit, x86_64, and KUnit coverage.

## Important APIs/Data Structures
The key configuration symbols are `GENERIC_PT`, `DEBUG_GENERIC_PT`, `IOMMU_PT`, `IOMMU_PT_AMDV1`, `IOMMU_PT_VTDSS`, `IOMMU_PT_RISCV64`, `IOMMU_PT_X86_64`, and `IOMMU_PT_KUNIT_TEST`. These symbols govern which template instantiations are compiled and which debug/runtime feature paths are enabled.

## Control Flow
The file has declarative Kconfig flow. `GENERIC_PT` gates all lower symbols. `IOMMU_PT` depends on IOMMU support and selects the IOMMU API. Each format depends on `!GENERIC_ATOMIC64` because the implementation uses 64-bit compare-exchange helpers. KUnit support depends on KUnit and is defaulted by `KUNIT_ALL_TESTS`.

## Dependencies
It depends on the kernel IOMMU support configuration, KUnit for tests, and architecture atomic support constraints. Intel IOMMU later selects the x86_64 and VT-d second-stage formats from its own Kconfig.

## Integration Points
The symbols feed `generic_pt/fmt/Makefile`, which builds `iommu_<format>.o` and optionally KUnit variants. Driver Kconfigs select these format symbols when their hardware needs a generic page table backend.

## Risks
Because the framework is largely header/template based, configuration mistakes can omit required format objects or enable features not supported by a backend. `DEBUG_GENERIC_PT` expands feature coverage and runtime checks, which is useful for tests but has production cost.

## Test/Build Signals
Build success with selected format symbols proves the template can instantiate that backend. `IOMMU_PT_KUNIT_TEST` provides the main test signal for generic page-table and IOMMU-page-table behavior across enabled formats.
