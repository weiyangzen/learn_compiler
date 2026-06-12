# Research: sources/linux/arch/arm/mach-omap2/prm44xx.h

## Purpose
This header defines the OMAP4430 PRM base address, instance offsets, common PM/RM register offsets, and PRM interrupt register locations used by OMAP4-style PRM code.

## Important APIs/data structures
- `OMAP4430_PRM_BASE` and `OMAP44XX_PRM_REGADDR()` for address construction.
- Instance macros such as `OMAP4430_PRM_OCP_SOCKET_INST`, `PRM_MPU_INST`, `PRM_DEVICE_INST`, and various functional-domain instances.
- Core offsets like `OMAP4_PRM_IRQSTATUS_MPU_OFFSET`, `OMAP4_PRM_IRQENABLE_MPU_OFFSET`, `OMAP4_PRM_IO_PMCTRL_OFFSET`, `OMAP4_PRM_RSTCTRL_OFFSET`, and `OMAP4_PM_PWSTCTRL`/`PWSTST`.

## Control flow
Declarative only. `prm44xx.c` and `prminst44xx.c` use these macros to locate interrupt, reset, PMCTRL, and powerdomain registers.

## Dependencies
- Consumed by OMAP4 PRM backend, PRM instance helper code, and OMAP4 PM assembly.

## Integration points
- `omap4_prcm_irq_setup` in `prm44xx.c` uses the IRQSTATUS/IRQENABLE and IO_PMCTRL offsets from here.
- `omap4_prminst_global_warm_sw_reset()` in `prminst44xx.c` uses `OMAP4_PRM_RSTCTRL_OFFSET`.

## Risks
- Shared use across later families means callers must not assume every OMAP4 offset maps unchanged on AM43xx, OMAP5, or DRA7.
- Raw address macros are easy to misuse outside the mapped PRM base.

## Test/build signals
- Compile-time inclusion in `prm44xx.c`, `prminst44xx.c`, and OMAP4 PM code.
- Runtime signal through successful PRM IRQ handling and power/reset register access.
