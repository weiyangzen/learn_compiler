# Research: sources/linux/drivers/iommu/io-pgtable-arm.h

## Purpose
Defines shared ARM LPAE TCR/VTCR encoding constants used by the ARM LPAE io-pgtable backend and its selftests.

## Important APIs/Data Structures
Defines granule encodings `ARM_LPAE_TCR_TG0_*` and `ARM_LPAE_TCR_TG1_*`, shareability encodings `ARM_LPAE_TCR_SH_*`, cacheability encodings `ARM_LPAE_TCR_RGN_*`, and physical size encodings `ARM_LPAE_TCR_PS_*`.

## Control Flow
No runtime control flow; the header provides compile-time constants for backend register configuration.

## Dependencies
Used by `io-pgtable-arm.c` and `io-pgtable-arm-selftests.c`. It relies only on include guards and scalar constants.

## Integration Points
The constants populate `cfg->arm_lpae_s1_cfg.tcr` and `cfg->arm_lpae_s2_cfg.vtcr` fields consumed by ARM IOMMU drivers.

## Risks
Values encode architecture-defined register fields; wrong constants would produce invalid page-table walker configuration. The header intentionally exposes only constants, so changes must be coordinated with backend logic.

## Test/Build Signals
Build inclusion by LPAE backend and KUnit selftests. Runtime validation comes indirectly from working TCR/VTCR settings in allocated page tables.
