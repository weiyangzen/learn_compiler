# Research: sources/linux/arch/arm/mach-omap2/cm33xx.c

## Purpose
This file implements the AM33xx CM backend. It handles module state polling, module enable or disable, clockdomain hardware-supervision transitions, context save or restore for clockdomains, and registration of the AM33xx low-level CM dispatch table.

## Important APIs/Data Structures
The primary exported items are `am33xx_clkdm_operations` and `am33xx_cm_init()`. Internally, helpers such as `_clkctrl_idlest()`, `_is_module_ready()`, and `_clktrctrl_write()` encapsulate AM33xx register semantics. `am33xx_cm_ll_data` is the `struct cm_ll_data` instance registered with the generic CM layer.

## Control Flow
The file starts with AM33xx-specific MMIO helpers over `cm_base`. It implements readiness tests by decoding `CM_*_CLKCTRL.IDLEST`, then adds wait loops for the generic CM wrappers. Module enable or disable paths update the `MODULEMODE` field. Clockdomain callbacks manipulate `CLKTRCTRL` state, optionally force wakeup or sleep, and save or restore transition context into `clkdm->context`. `am33xx_cm_init()` registers the backend with `cm_register()`, while the exit hook unregisters it.

## Dependencies
It depends on `clockdomain.h`, `cm.h`, `cm33xx.h`, `cm-regbits-34xx.h`, `cm-regbits-33xx.h`, and `prm33xx.h`. Under suspend-enabled builds it also reads `pm_suspend_target_state` from `<linux/suspend.h>`.

## Integration Points
`cm_common.c` uses the registered `am33xx_cm_ll_data` for generic CM operations on AM33xx-style hardware. TI81xx clockdomain data also reuses `am33xx_clkdm_operations`, so this backend supports more than just AM33xx proper. Clockdomain context save or restore is part of suspend integration.

## Risks
The standby workaround in `am33xx_clkdm_clk_disable()` is subtle and firmware-specific: it prevents sleeping `l4ls` in standby because CM3 PM firmware cannot wake it back up correctly. That means backend behavior depends on platform PM firmware assumptions outside this file. The file also mixes AM33xx-native fields with OMAP34xx-style `CLKSTCTRL` policy constants, which is correct here but easy to misread.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_SUSPEND` and successful linkage of `am33xx_clkdm_operations`. Runtime signals are correct module enable or disable behavior, no external aborts while probing disabled modules, and successful standby or suspend on AM33xx or TI81xx-class systems.
