# Research: sources/linux/drivers/iommu/arm/Makefile

## Purpose

This Makefile includes the ARM IOMMU subdirectories in the kernel build.

## Important APIs/Data Structures

- `obj-y += arm-smmu/ arm-smmu-v3/` unconditionally descends into both subdirectories. The actual object inclusion inside those directories remains controlled by their Kconfig symbols and local Makefiles.

## Control Flow

There is no runtime control flow. During kbuild traversal, this file adds the v1/v2 ARM SMMU directory and SMMUv3 directory to the build graph.

## Dependencies

It depends on kbuild's `obj-y` directory traversal semantics. Feature gating is delegated to the subdirectory Makefiles and Kconfig options.

## Integration Points

This is the bridge between the parent IOMMU build and ARM-specific IOMMU implementations. It ensures both `arm-smmu` and `arm-smmu-v3` can contribute objects when their local configuration symbols are enabled.

## Risks

Because traversal is unconditional, subdirectory Makefiles must correctly guard every object with configuration symbols. Removing a directory from this file would silently prevent all drivers under it from building, regardless of enabled Kconfig options.

## Test/Build Signals

A configured ARM IOMMU build should enter both subdirectories. Build output should include objects only when enabled by local `obj-$(CONFIG_...)` rules, not merely because this Makefile lists the directories.
