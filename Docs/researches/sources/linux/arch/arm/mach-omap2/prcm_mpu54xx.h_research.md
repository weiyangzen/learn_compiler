# Research: sources/linux/arch/arm/mach-omap2/prcm_mpu54xx.h

## Purpose
This header defines the OMAP54xx PRCM_MPU layout, including PRM/CM instances for CPU cluster 0 and cluster 1.

## Important APIs/data structures
- `OMAP54XX_PRCM_MPU_BASE` and `OMAP54XX_PRCM_MPU_REGADDR()` form addresses.
- Instance macros separate OCP socket, device, PRM C0/C1, and CM C0/C1 regions.
- Register offset macros cover PSCON count, fractional incrementer registers, per-CPU power-state registers, reset status, context, and clock control.

## Control flow
Declarative only. OMAP5 PRM code uses the shared partition-aware PRCM MPU helpers with these offsets to reach CPU-cluster registers.

## Dependencies
- Includes `prcm_mpu_44xx_54xx.h` and `common.h`.
- Paired with `prcm_mpu44xx.c` for actual mapped accessors.

## Integration points
- OMAP5 reuse of `omap44xx_prm_init()` depends on matching device-instance and partition conventions while using this header’s offsets.
- Suspend/resume and CPU powerdomain code can use the cluster-specific register definitions from here.

## Risks
- OMAP54xx splits CPU resources by cluster; callers must select the right PRM/CM instance.
- The header shares naming and helper style with OMAP4, increasing the chance of cross-family confusion.

## Test/build signals
- Compile-time consumers include OMAP5-oriented PRM/PM code.
- Runtime signal is correct CPU cluster reset and power control on OMAP5 hardware.
