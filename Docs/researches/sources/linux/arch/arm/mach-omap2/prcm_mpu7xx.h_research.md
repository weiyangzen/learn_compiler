# Research: sources/linux/arch/arm/mach-omap2/prcm_mpu7xx.h

## Purpose
This header describes the DRA7xx MPU PRCM block layout, mirroring the OMAP5 split-cluster organization but with DRA7-specific naming and register macros.

## Important APIs/data structures
- `DRA7XX_PRCM_MPU_BASE` and `DRA7XX_PRCM_MPU_REGADDR()` provide address construction.
- Instance macros define OCP socket, device, PRM C0/C1, and CM C0/C1 offsets.
- Register macros cover per-CPU power-state, reset, context, and clock-control offsets, plus fractional incrementer registers.

## Control flow
The file is declarative. DRA7 PRM and CPU PM code use these offsets with shared PRCM_MPU mapping and partition helpers.

## Dependencies
- Includes `prcm_mpu_44xx_54xx.h`.
- Depends on the shared PRCM_MPU access implementation in `prcm_mpu44xx.c`.

## Integration points
- DRA7 support in OMAP4-style PM code can supply these offsets when working with MPU PRCM registers.
- Shared `prminst44xx.c` partition logic can host the mapped base used for these definitions.

## Risks
- The header contains DRA7-specific names alongside OMAP5-like structure, so accidental family mixups are plausible.
- Incorrect CPU instance selection would corrupt the wrong cluster’s state.

## Test/build signals
- Compile-time users are DRA7 PM/PRM code paths.
- Runtime signal is proper CPU cluster low-power entry, reset, and resume behavior on DRA7.
