# Research: sources/linux/arch/powerpc/sysdev/Kconfig

## Purpose
Declares PowerPC `sysdev` configuration symbols for several low-level platform facilities, especially PCIe/MSI and Freescale power-management support, and includes the XICS/XIVE submenus.

## Important APIs/Data Structures
Defines boolean symbols `PPC4xx_PCI_EXPRESS`, `PPC4xx_HSTA_MSI`, `PPC_MSI_BITMAP`, `GE_FPGA`, and `FSL_CORENET_RCPM`. `PPC_MSI_BITMAP` defaults on for MPIC, FSL PCI, and PowerNV builds.

## Control Flow
There is no runtime logic; the file influences compile-time selection. `source` statements pull in `arch/powerpc/sysdev/xics/Kconfig` and `xive/Kconfig`, and symbol dependencies/defaults determine whether corresponding objects in `sysdev/Makefile` are built.

## Dependencies
Depends on core Kconfig infrastructure and global symbols like `PCI`, `PCI_MSI`, `44x`, `MPIC`, `FSL_PCI`, and `PPC_POWERNV`.

## Integration Points
Feeds the object-selection logic in `sysdev/Makefile` and all C/assembly sources in this subset that are guarded by these symbols, especially MSI bitmap support and `fsl_rcpm.c`.

## Risks
Changing defaults here can silently widen or shrink platform coverage. Because low-level interrupt and power-management objects often have few guards internally, incorrect Kconfig selection can create build or boot failures on unsupported SoCs.

## Test/Build Signals
Build signals are the presence or absence of dependent objects in the final architecture build. Runtime impact appears indirectly through enabled MSI, RCPM, XICS, or XIVE support.
