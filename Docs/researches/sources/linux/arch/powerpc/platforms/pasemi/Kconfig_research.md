# Research: sources/linux/arch/powerpc/platforms/pasemi/Kconfig

## Purpose
Defines support for PA Semi PWRficient systems and their optional board- and feature-level extensions. It captures the required baseline for PA6T-based platforms and optional Nemo, IOMMU, and MDIO support.

## Important APIs/Data Structures
Introduces `PPC_PASEMI` plus subordinate symbols `PPC_PASEMI_NEMO`, `PPC_PASEMI_IOMMU`, `PPC_PASEMI_IOMMU_DMA_FORCE`, and `PPC_PASEMI_MDIO`. The main platform selects MPIC, forced PCI, 64-bit hash MMU support, and serial debug.

## Control Flow
Kconfig first exposes the PA Semi platform under big-endian PPC64 Book3S, then conditionally reveals a menu of add-on features. Selecting those symbols changes which objects are built and what optional initialization paths become active inside `setup.c`, `iommu.c`, and `gpio_mdio.c`.

## Dependencies
Depends on PPC64 big-endian Book3S, and for MDIO additionally on `PHYLIB`. It indirectly controls reliance on MPIC, PCI, hash MMU code, and board-specific southbridge or IOMMU behavior.

## Integration Points
Feeds the PA Semi `Makefile` and aligns directly with conditional logic in `setup.c`, `iommu.c`, `pci.c`, and `gpio_mdio.c`. The Nemo and IOMMU symbols in particular explain several specialized branches in those files.

## Risks
Feature interactions matter: enabling PA Semi without matching optional support can leave specific boards functional but degraded, while enabling incompatible extras can add fragile hardware assumptions. The DMA-force-IOMMU option is especially behavior-changing because it alters the DMA engine’s addressing path.

## Test/Build Signals
Good signals are successful menu exposure, clean builds across combinations of PA Semi base support with Nemo, IOMMU, and MDIO enabled or disabled, and no missing-symbol link failures from optional object files.
