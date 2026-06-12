# Research: sources/linux/drivers/iommu/Kconfig

## Purpose
This file defines the main IOMMU subsystem configuration menu. It gates the generic IOMMU API, DMA remapping support, page-table format libraries, debugfs exposure, default DMA domain policy, and a range of hardware-specific IOMMU drivers.

## Important APIs/Data Structures
Important symbols include `IOMMU_SUPPORT`, `IOMMU_API`, `IOMMU_DMA`, `IOMMU_IOVA`, `IOMMU_SVA`, `IOMMU_IOPF`, `IOMMU_DEBUGFS`, default-domain choices (`IOMMU_DEFAULT_DMA_STRICT`, `IOMMU_DEFAULT_DMA_LAZY`, `IOMMU_DEFAULT_PASSTHROUGH`), and driver options such as `MSM_IOMMU`, `EXYNOS_IOMMU`, `VIRTIO_IOMMU`, `APPLE_DART`, and `SPRD_IOMMU`. It also sources vendor submenus for AMD, ARM, Intel, iommufd, RISC-V, and generic page tables.

## Control Flow
Kconfig exposes `IOMMU_SUPPORT` only when `MMU` is enabled. Inside that menu, generic page-table helpers can be selected by drivers, debugfs can be enabled when `DEBUG_FS` is present, and the default domain choice becomes visible when `IOMMU_API` is selected. Vendor Kconfig fragments are sourced before several platform-specific driver entries, allowing hardware drivers to select common subsystem features.

## Dependencies
Dependencies vary by symbol: `IOMMU_DMA` defaults on for ARM64, X86, and S390 and selects DMA helper infrastructure; OF support depends on `OF && IOMMU_API`; IRQ remapping depends on x86 APIC/MSI/ACPI support; individual drivers depend on architecture and bus capabilities. The file relies on the sourced vendor Kconfigs to define their own driver-specific symbols.

## Integration Points
The companion `drivers/iommu/Makefile` consumes many symbols defined here. The selected domain policy maps to kernel command-line equivalents and influences DMA API behavior. `IOMMU_DEBUGFS` enables top-level debugfs infrastructure used by drivers such as AMD's optional debugfs file.

## Risks
Misconfigured dependencies can expose drivers on unsupported architectures or omit required generic helpers. The default domain choice has security/performance implications: strict mode prioritizes isolation, lazy mode delays invalidation for performance, and passthrough reduces isolation. Compile-test paths improve coverage but may not reflect runtime viability.

## Test/Build Signals
Signals include Kconfig dependency resolution, expected symbol selection by hardware drivers, successful builds across architecture and compile-test configurations, and correct object inclusion in the IOMMU Makefile. Runtime validation depends on selected drivers registering with the IOMMU core and honoring the configured default domain policy.
