# Research: sources/linux/arch/arm/mach-omap2/prcm_mpu44xx.c

## Purpose
This file provides low-level PRCM_MPU register access for OMAP4-class SoCs and initializes the global PRCM_MPU base mapping.

## Important APIs/data structures
- `struct omap_domain_base prcm_mpu_base` stores the mapped PRCM_MPU base.
- `omap4_prcm_mpu_read_inst_reg()` and `omap4_prcm_mpu_write_inst_reg()` perform raw instance-relative reads and writes.
- `omap2_set_globals_prcm_mpu()` installs the mapped virtual base and fills the physical base constant.

## Control flow
Initialization code maps the PRCM_MPU block and calls `omap2_set_globals_prcm_mpu()`. After that, OMAP4+ partition-aware PRM code can copy `prcm_mpu_base` into the partition table and use it through `prminst44xx.c`.

## Dependencies
- Includes `iomap.h`, `common.h`, `prcm_mpu44xx.h`, and `cm-regbits-44xx.h`.
- Relies on `readl_relaxed()` and `writel_relaxed()` for MMIO.

## Integration points
- `omap_prm_base_init()` in `prminst44xx.c` copies `prcm_mpu_base` into the PRCM MPU partition slot.
- Headers `prcm_mpu44xx.h`, `prcm_mpu54xx.h`, and `prcm_mpu7xx.h` define the instance/register offsets consumed by callers.

## Risks
- No locking is provided; higher layers must serialize read-modify-write sequences.
- Base initialization must happen before any PRCM_MPU partition access or later code will fault.

## Test/build signals
- Build signal is successful linkage with `prcm_mpu_44xx_54xx.h` externs.
- Runtime signal is correct access to CPU power/reset/clock registers through the PRCM MPU partition.
