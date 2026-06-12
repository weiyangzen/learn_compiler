# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/Makefile

## Purpose

This Makefile defines the SMMUv3 driver object composition and the optional KUnit test module.

## Important APIs/Data Structures

- `obj-$(CONFIG_ARM_SMMU_V3) += arm_smmu_v3.o` builds the aggregate SMMUv3 object when the driver is enabled.
- `arm_smmu_v3-y := arm-smmu-v3.o` makes the core implementation mandatory within the aggregate object.
- `arm_smmu_v3-$(CONFIG_ARM_SMMU_V3_IOMMUFD) += arm-smmu-v3-iommufd.o` adds iommufd/vIOMMU support.
- `arm_smmu_v3-$(CONFIG_ARM_SMMU_V3_SVA) += arm-smmu-v3-sva.o` adds SVA support.
- `arm_smmu_v3-$(CONFIG_TEGRA241_CMDQV) += tegra241-cmdqv.o` adds NVIDIA CMDQ-V support.
- `obj-$(CONFIG_ARM_SMMU_V3_KUNIT_TEST) += arm-smmu-v3-test.o` builds the KUnit tests separately.

## Control Flow

This is a kbuild composition file. Configuration symbols select which source files are linked into `arm_smmu_v3.o`, while KUnit tests are built as their own object under the test symbol.

## Dependencies

The rules depend on the symbols defined in `sources/linux/drivers/iommu/arm/Kconfig`. Optional objects depend on matching declarations and exports in the core SMMUv3 code and headers.

## Integration Points

The aggregate object is what the parent ARM IOMMU Makefile exposes to the larger kernel build. Optional objects in this file correspond directly to the listed SVA, iommufd, and CMDQ-V source files. The test object imports symbols exported for KUnit by the SMMUv3 implementation.

## Risks

Object ordering is simple, but missing guards in C headers can break builds when optional files are omitted. The KUnit test object depends on SVA being enabled by Kconfig; if that relationship changes, tests that call SVA helpers may fail to link.

## Test/Build Signals

Build with `CONFIG_ARM_SMMU_V3=y` should create `arm_smmu_v3.o` from at least `arm-smmu-v3.o`. Enabling `ARM_SMMU_V3_IOMMUFD`, `ARM_SMMU_V3_SVA`, or `TEGRA241_CMDQV` should add exactly the corresponding object. Enabling `ARM_SMMU_V3_KUNIT_TEST` should build `arm-smmu-v3-test.o`.
