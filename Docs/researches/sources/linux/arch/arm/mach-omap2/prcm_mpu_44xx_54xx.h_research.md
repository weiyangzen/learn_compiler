# Research: sources/linux/arch/arm/mach-omap2/prcm_mpu_44xx_54xx.h

## Purpose
This small shared header exposes the common PRCM_MPU base object and accessors used by OMAP4/OMAP5/DRA7 style code.

## Important APIs/data structures
- `extern struct omap_domain_base prcm_mpu_base` is the shared mapped base descriptor.
- `omap4_prcm_mpu_read_inst_reg()` and `omap4_prcm_mpu_write_inst_reg()` provide raw instance-relative access.
- `omap2_set_globals_prcm_mpu()` installs the mapped base during boot.

## Control flow
Boot mapping code calls `omap2_set_globals_prcm_mpu()`, then partition-aware code and SoC-specific headers use the exported accessors and base object.

## Dependencies
- Includes `prcm-common.h` for `struct omap_domain_base`.
- Implemented by `prcm_mpu44xx.c`.

## Integration points
- Included by SoC-specific PRCM_MPU headers for OMAP4/5/DRA7.
- Used by `prminst44xx.c` when populating PRCM partition bases.

## Risks
- The API is intentionally minimal and unguarded; misuse before initialization will crash.
- The naming is OMAP4-centric even though it serves later families too.

## Test/build signals
- Build signal is successful resolution of the extern symbols across PRCM MPU users.
- Runtime signal is valid mapped access to PRCM MPU partitions.
