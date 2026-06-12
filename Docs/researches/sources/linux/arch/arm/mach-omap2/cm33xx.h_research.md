# Research: sources/linux/arch/arm/mach-omap2/cm33xx.h

## Purpose
This header defines AM33xx CM base addresses, module-instance offsets, selected register offsets, and the AM33xx CM backend init prototype.

## Important APIs/Data Structures
The macro interface includes `AM33XX_CM_BASE`, `AM33XX_CM_REGADDR()`, instance offsets such as `AM33XX_CM_PER_MOD` and `AM33XX_CM_WKUP_MOD`, specific register offsets like `AM33XX_CM_PER_EMIF_CLKCTRL_OFFSET`, and the init prototype `am33xx_cm_init(const struct omap_prcm_init_data *data)`.

## Control Flow
There is no implementation here. The header supplies address constants used by the AM33xx CM backend and any AM33xx clockdomain descriptions.

## Dependencies
It includes `cm.h`, `cm-regbits-33xx.h`, and `prcm-common.h`, binding generic CM interfaces to AM33xx-specific register layout.

## Integration Points
`cm33xx.c` uses these instance and offset macros to implement module and clockdomain operations. Other AM33xx code may use the absolute-address macros directly when defining clocks or register dumps.

## Risks
The file only publishes a subset of AM33xx registers, so consumers must not assume it is exhaustive. Any wrong instance or offset will compromise backend access in `cm33xx.c`.

## Test/Build Signals
Build success of `cm33xx.c` is the primary signal. Runtime validation comes from correct AM33xx module readiness polling, module mode writes, and clockdomain control.
