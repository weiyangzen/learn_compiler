# Research: sources/linux/arch/powerpc/sysdev/Makefile

## Purpose
Selects which low-level PowerPC `sysdev` objects are built based on architecture and feature Kconfig symbols.

## Important APIs/Data Structures
The file maps configuration symbols to objects such as `ehv_pic.o`, `dart_iommu.o`, `fsl_pci.o`, `fsl_msi.o`, `fsl_lbc.o`, `fsl_gtm.o`, `fsl_rcpm.o`, `cpm2.o`, `cpm2_pic.o`, and `6xx-suspend.o`. It also aggregates MSI-related object lists like `mpic-msi-obj-y` and `fsl-msi-obj-y`.

## Control Flow
Pure build-time flow: Kbuild expands the `obj-*` assignments according to configuration, conditionally adds subdirectories (`xics/`, `xive/`, `ge/`), and includes suspend-only objects under `ifdef CONFIG_SUSPEND`.

## Dependencies
Depends on architecture Kconfig symbols, the local source files, and Kbuild’s `obj-*` semantics.

## Integration Points
This file is the build glue for every source in this work item under `arch/powerpc/sysdev`, tying Kconfig outcomes to actual compilation and linkage.

## Risks
Duplicate or inconsistent object assignments can change link ordering or unexpectedly include multiple implementations. Because these are platform primitives, accidental object selection errors often fail at boot rather than compile time.

## Test/Build Signals
The direct signal is whether the expected `.o` files appear in the architecture build. Missing symbols or duplicate implementation conflicts indicate Makefile/Kconfig mismatches.
