# Research: sources/linux/arch/arm/mach-omap2/prcm43xx.h

## Purpose
This header defines AM43xx PRM and CM partition/instance offsets, IRQ register offsets, and clockdomain offsets used by AM43xx low-level power-management code.

## Important APIs/data structures
- `AM43XX_PRM_PARTITION` and `AM43XX_CM_PARTITION` identify the AM43xx PRCM partition layout.
- `AM43XX_PRM_*_INST` macros enumerate PRM instance offsets such as `MPU`, `WKUP`, and `DEVICE`.
- `AM43XX_PRM_IRQSTATUS_MPU_OFFSET`, `AM43XX_PRM_IRQENABLE_MPU_OFFSET`, and `AM43XX_PRM_IO_PMCTRL_OFFSET` identify key interrupt and I/O wakeup registers.
- `AM43XX_CM_*_CDOFFS` macros describe clockdomain sub-offsets within CM instances.

## Control flow
The file is purely declarative. `prm44xx.c` reuses these AM43xx-specific offsets when it detects `ti,am4-prcm` and shrinks the generic OMAP4 PRCM-IRQ setup to the AM43xx single-register layout.

## Dependencies
- Consumed by `prm44xx.c`, `sleep43xx.S`, and any AM43xx PRCM register accessor code.
- Complements the generic structures from `prcm-common.h` and `prm.h`.

## Integration points
- `omap44xx_prm_init()` in [sources/linux/arch/arm/mach-omap2/prm44xx.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mach-omap2/prm44xx.c:722) switches to these offsets for AM43xx.
- `sleep43xx.S` uses the CM and PRM offsets to gate EMIF/MPU blocks during deep sleep.

## Risks
- AM43xx is wired through the OMAP4-style PRM implementation, so incorrect offsets here would break runtime adaptation.
- Partition and instance naming is similar to OMAP4/5 but not identical; accidental mixing is easy.

## Test/build signals
- Compile-time users are `prm44xx.c` and `sleep43xx.S`.
- Runtime signal is successful AM43xx suspend/resume and PRCM IRQ handling with a single IRQSTATUS/IRQENABLE register pair.
