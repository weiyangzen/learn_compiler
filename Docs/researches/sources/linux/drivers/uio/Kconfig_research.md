# Research: sources/linux/drivers/uio/Kconfig

## Purpose
This file defines the Kconfig menu for the Userspace I/O subsystem and its UIO drivers. It controls whether the UIO core and individual platform, PCI, Hyper-V, DFL, and Freescale eLBC/GPCM drivers are built.

## Important APIs and Data Structures
The important symbols are `UIO`, `UIO_CIF`, `UIO_PDRV_GENIRQ`, `UIO_DMEM_GENIRQ`, `UIO_AEC`, `UIO_SERCOS3`, `UIO_PCI_GENERIC`, `UIO_NETX`, `UIO_FSL_ELBC_GPCM`, `UIO_FSL_ELBC_GPCM_NETX5152`, `UIO_MF624`, `UIO_HV_GENERIC`, `UIO_DFL`, and `UIO_PCI_GENERIC_SVA`. Several symbols depend on buses or subsystems such as PCI, HAS_IOMEM, HYPERV, DFL, FSL_LBC, and IOMMU_SVA.

## Control Flow
Kconfig has declarative flow: enabling `UIO` exposes the submenu, and subordinate `tristate` symbols select which objects are built by the Makefile. The NETX5152 option only appears under the Freescale eLBC/GPCM driver and enables its type-specific interrupt/init hooks.

## Dependencies
The file depends on kernel Kconfig infrastructure and subsystem symbols for PCI, platform devices, OF, Hyper-V VMBus, DFL, Freescale local bus, and IOMMU SVA.

## Integration Points
The selected symbols are consumed directly by `drivers/uio/Makefile`, which maps each enabled config to its object file. Help text documents the intended hardware or generic binding model for each UIO driver.

## Risks
Because UIO exposes device MMIO and interrupts to userspace, enabling generic drivers can create broad hardware access surfaces. Missing dependencies would lead to link failures, while overly broad options can bind devices that are better handled by a kernel driver. The FSL NETX5152 option changes behavior inside `uio_fsl_elbc_gpcm.c`.

## Test and Build Signals
Build signals are `oldconfig`/`menuconfig` visibility and successful object selection for enabled symbols. Runtime signals depend on selected drivers creating `/dev/uioX` devices and corresponding sysfs entries.
