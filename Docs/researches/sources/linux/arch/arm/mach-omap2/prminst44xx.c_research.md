# Research: sources/linux/arch/arm/mach-omap2/prminst44xx.c

## Purpose
This file implements partition-aware PRM instance access for OMAP4-style SoCs. It stores mapped partition bases, exposes register read/write/RMW helpers, handles hard-reset sequencing, and provides the global warm software reset primitive used by the OMAP4-style backend.

## Important APIs/data structures
- `_prm_bases[OMAP4_MAX_PRCM_PARTITIONS]` stores mapped base descriptors per partition.
- `prm_dev_inst` caches the device PRM instance offset selected by family-specific init.
- Access APIs: `omap4_prminst_read_inst_reg()`, `omap4_prminst_write_inst_reg()`, and `omap4_prminst_rmw_inst_reg_bits()`.
- Reset APIs: `omap4_prminst_is_hardreset_asserted()`, `omap4_prminst_assert_hardreset()`, `omap4_prminst_deassert_hardreset()`, and `omap4_prminst_global_warm_sw_reset()`.
- `omap_prm_base_init()` populates the partition-base table from `prm_base` and `prcm_mpu_base`.

## Control flow
During OMAP4-style backend initialization, `omap_prm_base_init()` copies the already-mapped PRM and PRCM_MPU bases into the partition table. The backend records the family-specific device PRM instance with `omap4_prminst_set_prm_dev_inst()`. Runtime callers then use the partition-aware helpers to read or update per-instance registers. Hard-reset deassertion follows the standard sequence of checking current state, clearing reset status, clearing reset control, and polling until completion. Global reset sets the warm-reset bit in the selected device instance and performs an OCP barrier readback.

## Dependencies
- Depends on `iomap.h`, `common.h`, `prcm-common.h`, `prm44xx.h`, `prm54xx.h`, `prm7xx.h`, `prminst44xx.h`, `prm-regbits-44xx.h`, `prcm44xx.h`, `prcm43xx.h`, `prcm_mpu44xx.h`, and `soc.h`.

## Integration points
- `prm44xx.c` delegates its hard-reset and reset-system callbacks to the functions in this file.
- PRM partition IDs from `prcm44xx.h` and PRCM_MPU base state from `prcm_mpu44xx.c` both feed this implementation.

## Risks
- Accessors use `BUG_ON()` for invalid partitions or unmapped bases, so misconfiguration crashes immediately rather than failing gracefully.
- The device instance must be set before any global reset or VCVP access path that depends on it.
- Shared use across OMAP4/5/DRA7/AM43xx increases the importance of correct partition and device-instance setup.

## Test/build signals
- Compile-time signal via linkage into the OMAP4-style PRM backend.
- Runtime signal through successful partitioned register access, hard-reset sequencing, and warm-reset initiation.
