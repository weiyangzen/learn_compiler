# Research: sources/linux/arch/arm/mach-omap2/powerdomains43xx_data.c

## Purpose
Defines AM43xx powerdomain descriptors and registers them through the OMAP4-style powerdomain backend, with one AM43xx-specific voltage-domain association override.

## Important APIs/Data Structures
- Powerdomain objects: `gfx_43xx_pwrdm`, `mpu_43xx_pwrdm`, `rtc_43xx_pwrdm`, `wkup_43xx_pwrdm`, `tamper_43xx_pwrdm`, `cefuse_43xx_pwrdm`, and `per_43xx_pwrdm`.
- Registration array: `powerdomains_am43xx[]`.
- Helper `am43xx_check_vcvp()` is assigned into `omap4_pwrdm_operations.pwrdm_has_voltdm`.
- Init hook: `am43xx_powerdomains_init()`.

## Control Flow
- `am43xx_powerdomains_init()` patches the backend callback, registers the OMAP4-style powerdomain ops, registers the AM43xx domains, and completes init.
- The file is otherwise declarative data describing supported states and memory-bank capabilities.

## Dependencies
- Depends on `powerdomain.h`, PRCM common helpers, and AM43xx/OMAP4-style PRCM layout headers.

## Integration Points
- Feeds AM43xx runtime PM in combination with `pm33xx-core.c` and the generic powerdomain layer.
- The `pwrdm_has_voltdm` override adjusts how the generic registry resolves voltage-domain associations.

## Risks
- Mutating `omap4_pwrdm_operations` in-place is effective but global, so ordering assumptions matter.
- AM43xx support mixes AMx3-style PM flows with OMAP4-style powerdomain backend logic, which increases coupling risk.

## Test/Build Signals
- Build signal is successful AM43xx PM compilation.
- Runtime signals are correct domain registration and functioning suspend/resume on AM437x-class platforms.
