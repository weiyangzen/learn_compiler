# Research: sources/linux/drivers/ufs/host/Makefile

## Purpose
This Makefile maps UFS host Kconfig symbols to the object files compiled into the kernel or modules. It is the build bridge between the UFS host configuration menu and the actual bus/vendor glue drivers.

## Important APIs/Data Structures
The key data is the `obj-$(CONFIG_...) += ...` table. In this subset, `SCSI_UFS_DWC_TC_PCI` builds `tc-dwc-g210-pci.o`, `ufshcd-dwc.o`, and `tc-dwc-g210.o`; `SCSI_UFS_DWC_TC_PLATFORM` builds the platform equivalent plus the same shared DWC/test-chip helpers; `SCSI_UFS_CDNS_PLATFORM`, `SCSI_UFS_EXYNOS`, `SCSI_UFS_HISI`, `SCSI_UFS_MEDIATEK`, `SCSI_UFS_TI_J721E`, and `SCSI_UFS_AMD_VERSAL2` build the matching glue objects. AMD Versal2 also pulls in `ufshcd-dwc.o`.

## Control Flow
There is no runtime path. Kbuild expands each `obj-y` or `obj-m` assignment according to the resolved Kconfig value, then links either built-in objects or module objects. Shared object inclusion is expressed by repeating common objects in the relevant config lines.

## Dependencies
The Makefile depends on Kconfig to prevent invalid combinations. It assumes shared support sources such as `ufshcd-dwc.c`, `ufshcd-pci.c`, and `ufshcd-pltfrm.c` exist in the same directory, though those sources are outside this work item.

## Integration Points
This file integrates all listed C drivers into the kernel build. It also defines which drivers share implementation: Synopsys G210 PCI/platform and AMD Versal2 rely on DWC helpers, while TI J721E is a standalone parent glue object that can populate a child Cadence controller.

## Risks
Missing a shared object causes unresolved symbols at link time, while adding one under the wrong config can duplicate objects in built-in links. A Kconfig symbol rename must be reflected here or the driver silently stops building.

## Test/Build Signals
Build signals are direct: `make drivers/ufs/host/` or a targeted kernel build should show the expected object compilation when each symbol is enabled. Link errors for `ufshcd_dwc_*` or `tc_dwc_g210_*` would point to incorrect shared-object mapping.
