# Research: sources/linux/drivers/iommu/arm/Kconfig

## Purpose

This Kconfig file defines build-time configuration for ARM IOMMU drivers in this directory: ARM SMMU v1/v2, implementation quirks/debug options, ARM SMMUv3, SMMUv3 SVA, SMMUv3 iommufd development support, SMMUv3 KUnit tests, NVIDIA Tegra241 CMDQ-V support, and Qualcomm IOMMU support.

## Important APIs/Data Structures

- `config ARM_SMMU` enables ARM System MMU architecture v1/v2 support and selects `IOMMU_API`, `IOMMU_IO_PGTABLE_LPAE`, and ARM DMA-IOMMU support on ARM.
- `config ARM_SMMU_LEGACY_DT_BINDINGS`, `ARM_SMMU_DISABLE_BYPASS_BY_DEFAULT`, `ARM_SMMU_MMU_500_CPRE_ERRATA`, `ARM_SMMU_QCOM`, and `ARM_SMMU_QCOM_DEBUG` tune v1/v2 behavior and implementation-specific support.
- `config ARM_SMMU_V3` enables SMMUv3 on ARM64 and selects the IOMMU API, LPAE io-pgtable support, generic MSI IRQ support, and `IOMMUFD_DRIVER` when iommufd is enabled.
- `config ARM_SMMU_V3_SVA`, `ARM_SMMU_V3_IOMMUFD`, `ARM_SMMU_V3_KUNIT_TEST`, and `TEGRA241_CMDQV` gate optional SMMUv3 features.
- `config QCOM_IOMMU` enables the standalone Qualcomm IOMMU driver and selects SCM, IOMMU API, LPAE io-pgtable support, and ARM DMA-IOMMU.

## Control Flow

The file is declarative. Options nested under `if ARM_SMMU` are visible only when the v1/v2 driver is enabled, and options nested under `if ARM_SMMU_V3` are visible only with SMMUv3 enabled. Dependencies constrain architecture and framework availability, while `select` clauses pull in required common subsystems.

## Dependencies

The primary architecture dependencies are `ARM64` or `ARM` for `ARM_SMMU`, `ARM64` for `ARM_SMMU_V3`, and `ARCH_QCOM` or `COMPILE_TEST` for `QCOM_IOMMU`. Atomic64 limitations are expressed with `!GENERIC_ATOMIC64` for LPAE io-pgtable users that require atomic operations. Optional features depend on `IOMMUFD`, `KUNIT`, or platform symbols.

## Integration Points

The symbols here directly control the Makefiles in `sources/linux/drivers/iommu/arm` and `arm-smmu-v3`, selecting which objects are built. They also select shared kernel frameworks consumed by the C sources, including IOMMU core, SVA, IOPF, MMU notifier, MSI IRQ, and iommufd driver integration.

## Risks

Changing dependencies or selects can create impossible builds, especially around LPAE io-pgtable atomic requirements, SVA's need for IOPF/MMU notifier, and iommufd support being experimental. The bypass-related options affect security defaults for unmatched streams. KUnit tests depend on SVA because they exercise SVA context-descriptor construction.

## Test/Build Signals

Build matrix signals include `ARM_SMMU`, `ARM_SMMU_V3`, `ARM_SMMU_V3_SVA`, `ARM_SMMU_V3_IOMMUFD`, `ARM_SMMU_V3_KUNIT_TEST`, `TEGRA241_CMDQV`, and `QCOM_IOMMU` combinations. Expected outputs are corresponding objects in the Makefiles and no missing selected framework symbols.
