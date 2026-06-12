# Research: sources/linux/arch/arm/mach-omap2/prcm44xx.h

## Purpose
This header defines the PRCM partition numbering shared by OMAP4, OMAP5, and DRA7 class devices. It provides the partition identifiers used by partition-aware PRM/CM helpers.

## Important APIs/data structures
- `OMAP4430_*_PARTITION`, `OMAP54XX_*_PARTITION`, and `DRA7XX_*_PARTITION` enumerate valid partition IDs.
- `OMAP4_MAX_PRCM_PARTITIONS` sizes partition-base arrays such as `_prm_bases` in `prminst44xx.c`.

## Control flow
The macros are consumed during base initialization. `omap_prm_base_init()` copies mapped PRM and PRCM_MPU bases into slots indexed by these partition IDs, and later register accessors validate the supplied partition against `OMAP4_MAX_PRCM_PARTITIONS`.

## Dependencies
- Used by `prminst44xx.c`, `prm44xx.c`, PRCM MPU access helpers, and SoC-specific PRM headers.

## Integration points
- `omap4_prminst_read_inst_reg()` and related helpers use these partition IDs as stable addressing keys.
- Powerdomain structures carry `prcm_partition` values that must match this numbering.

## Risks
- A wrong partition ID breaks all indirect register accesses for the affected SoC.
- The shared numbering covers multiple SoC families, so callers must not assume all partitions exist on all chips.

## Test/build signals
- Strong compile-time signal: partition constants are referenced directly by OMAP4+ PRM code.
- Runtime signal: no `BUG_ON` from partition validation in `prminst44xx.c` and correct power/reset register access.
