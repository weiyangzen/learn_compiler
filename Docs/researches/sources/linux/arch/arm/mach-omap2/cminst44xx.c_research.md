# Research: sources/linux/arch/arm/mach-omap2/cminst44xx.c

## Purpose
This file implements the OMAP4-style CM backend used by OMAP4, OMAP5, DRA7xx, and AM43xx-like hardware. It abstracts split PRCM partitions, module state polling, static dependency control, clockdomain transitions, and backend registration.

## Important APIs/Data Structures
Key exported items are `omap4_clkdm_operations`, `am43xx_clkdm_operations`, and `omap4_cm_init()`. Internally, `_cm_bases[]` stores per-partition MMIO bases copied from PRM, CM1, CM2, and PRCM_MPU mappings. Helper functions like `omap4_cminst_read_inst_reg()`, `_clkctrl_idlest()`, `omap4_cminst_module_enable()`, and `omap4_cminst_xlate_clkctrl()` implement the backend contract. The local `omap4xxx_cm_ll_data` is the `struct cm_ll_data` registered with `cm_common.c`.

## Control Flow
Initialization starts with `omap_cm_base_init()`, which populates `_cm_bases` from previously mapped global PRCM bases. The backend then provides helpers to read or write registers in any PRCM partition, decode module readiness from `IDLEST`, update `MODULEMODE`, and manage `CLKTRCTRL`. Clockdomain callbacks add or remove wakeup or sleep dependencies via `CM_STATICDEP`, perform allow-idle or deny-idle transitions, and save or restore per-clockdomain context. `omap4_cm_init()` registers the backend with the generic CM layer; the exit hook unregisters it.

## Dependencies
It depends on `clockdomain.h`, `cm.h`, `cm1_44xx.h`, `cm2_44xx.h`, `cm44xx.h`, `cm-regbits-34xx.h`, `prcm44xx.h`, `prm44xx.h`, `prcm_mpu44xx.h`, and `prcm-common.h`. It also assumes global PRCM bases such as `prm_base` and `prcm_mpu_base` have already been initialized.

## Integration Points
`cm_common.c` dispatches OMAP4-style CM wrapper calls into this backend. OMAP4, OMAP5, DRA7xx, and AM43xx clockdomain data all rely on the callback sets defined here. The file is also the bridge between multiple partition base mappings and the generic clockdomain code.

## Risks
The split-partition model is the main complexity. Incorrect partition selection or base population breaks access to PRM-, CM1-, CM2-, or PRCM_MPU-hosted clockdomains. The reuse of OMAP34xx `CLKSTCTRL` symbolic values for OMAP4-style context restore is intentional but non-obvious. There is also a subtle difference between full `omap4_clkdm_operations` and reduced `am43xx_clkdm_operations`, so consumers must choose the right callback table.

## Test/Build Signals
The build signal is successful compilation and linkage across multiple SoC families. Runtime signals are correct partitioned register access, working module-ready waits, and stable dependency handling on OMAP4-style PRCM hardware.
