# Research: sources/linux/drivers/iommu/arm/arm-smmu/Makefile

## Purpose

This Makefile selects the Arm SMMU v1/v2 driver objects and related optional implementation files for kernel builds. It wires the generic Arm SMMU driver, NVIDIA implementation support, optional Qualcomm support, and the separate Qualcomm IOMMU driver to kernel configuration symbols.

## Important APIs/Data Structures

- `obj-$(CONFIG_QCOM_IOMMU) += qcom_iommu.o` builds the separate Qualcomm IOMMU driver when enabled.
- `obj-$(CONFIG_ARM_SMMU) += arm_smmu.o` creates the composite Arm SMMU module/object.
- `arm_smmu-objs += arm-smmu.o arm-smmu-impl.o arm-smmu-nvidia.o` always links the core Arm SMMU code, generic implementation quirks, and NVIDIA implementation support into `arm_smmu` when `CONFIG_ARM_SMMU` is enabled.
- `arm_smmu-$(CONFIG_ARM_SMMU_QCOM)` and `arm_smmu-$(CONFIG_ARM_SMMU_QCOM_DEBUG)` conditionally add Qualcomm implementation and debug objects.

## Control Flow

- The file has no runtime control flow. Build-time control flow is driven by Kbuild variable expansion from configuration symbols.
- Enabling `CONFIG_ARM_SMMU` links the base Arm SMMU object from the listed component objects.
- Enabling Qualcomm-specific options appends additional objects to that same composite target.
- Enabling `CONFIG_QCOM_IOMMU` builds a separate object target outside the composite `arm_smmu` target.

## Dependencies

- This Makefile depends on Kbuild syntax and kernel configuration symbols `CONFIG_QCOM_IOMMU`, `CONFIG_ARM_SMMU`, `CONFIG_ARM_SMMU_QCOM`, and `CONFIG_ARM_SMMU_QCOM_DEBUG`.
- `arm-smmu-impl.c` and `arm-smmu-nvidia.c` are part of the unconditional object list for the Arm SMMU composite target.
- The core `arm-smmu.o` and optional Qualcomm files are referenced but not part of this work item's source review.

## Integration Points

- The build system uses this file to decide which implementation hooks are available to the Arm SMMU v1/v2 driver.
- `arm-smmu-impl.c` can call NVIDIA and optional Qualcomm implementation initialization because this Makefile links those objects into the same composite target when their symbols are available.
- Kernel configuration controls whether Qualcomm extensions are present without changing generic Arm SMMU source code.

## Risks

- Because `arm-smmu-nvidia.o` is always linked with `CONFIG_ARM_SMMU`, its code must remain safe on non-NVIDIA systems and depend on runtime compatible checks.
- Optional object ordering and symbol visibility matter for implementation initialization and module init/exit paths.
- Mistyping a composite-object variable would silently omit implementation support or create unresolved symbols in specific configurations.

## Test/Build Signals

- Build signal: `CONFIG_ARM_SMMU=y/m` should produce an `arm_smmu` target containing `arm-smmu.o`, `arm-smmu-impl.o`, and `arm-smmu-nvidia.o`.
- Configuration signal: `CONFIG_ARM_SMMU_QCOM` and `CONFIG_ARM_SMMU_QCOM_DEBUG` should add their respective objects only when enabled.
- Link signal: `arm_smmu_impl_init()` should resolve references to NVIDIA support unconditionally and Qualcomm support only under the matching config guards.
