# Research: sources/linux/drivers/ufs/host/Kconfig

## Purpose
This Kconfig fragment exposes build-time choices for UFS host controller support under PCI and platform buses, plus vendor-specific glue drivers. It lets integrators select the generic UFSHCD PCI/platform front ends and then layer Cadence, Synopsys DWC test-chip, Qualcomm, MediaTek, HiSilicon, Renesas, TI J721E, Exynos, Unisoc, Rockchip, or AMD Versal2 support on top.

## Important APIs/Data Structures
The important symbols in this file are configuration symbols rather than C APIs. `SCSI_UFSHCD_PCI` and `SCSI_UFSHCD_PLATFORM` are the base selectors for bus glue. `SCSI_UFS_DWC_TC_PCI`, `SCSI_UFS_DWC_TC_PLATFORM`, `SCSI_UFS_CDNS_PLATFORM`, `SCSI_UFS_TI_J721E`, `SCSI_UFS_EXYNOS`, `SCSI_UFS_HISI`, `SCSI_UFS_MEDIATEK`, and `SCSI_UFS_AMD_VERSAL2` map directly to drivers covered by this work item. `SCSI_UFS_VARIABLE_SG_ENTRY_SIZE` defaults on for Exynos inline crypto.

## Control Flow
There is no runtime control flow. The dependency graph drives whether objects are built: bus support must be enabled first, then compatible SoC/vendor support can be selected. `tristate` options can be built in or as modules, while `SCSI_UFS_VARIABLE_SG_ENTRY_SIZE` is a hidden boolean derived from Exynos crypto selection.

## Dependencies
Dependencies encode platform assumptions: PCI support for PCI UFSHCD, `HAS_IOMEM` for platform UFSHCD, OF for device-tree glue, architecture gates such as `ARCH_MEDIATEK`, `ARCH_EXYNOS`, `ARCH_K3`, `ARCH_ZYNQMP`, and `COMPILE_TEST` where cross-build coverage is supported. Some entries also depend on `PM`, `RESET_CONTROLLER`, or `GENERIC_MSI_IRQ`; MediaTek selects `PHY_MTK_UFS` and `RESET_TI_SYSCON`.

## Integration Points
The file integrates with `drivers/ufs/host/Makefile`, where each symbol controls object inclusion. It also expresses whether a vendor driver is expected to sit over `ufshcd-pltfrm.o`, `ufshcd-pci.o`, or shared `ufshcd-dwc.o` support.

## Risks
Incorrect dependencies can create compile failures, invisible drivers, or unusable modules on valid hardware. `select` statements can pull in reset/PHY support unexpectedly. Architecture-only dependencies limit build coverage unless `COMPILE_TEST` is present.

## Test/Build Signals
Useful signals are `olddefconfig`/`menuconfig` visibility, allyesconfig or targeted `M=drivers/ufs/host` builds, and verifying the Makefile emits the expected object for each enabled symbol. For this subset, enabling each listed symbol should include exactly the corresponding listed driver object plus any shared DWC/platform object declared by the Makefile.
