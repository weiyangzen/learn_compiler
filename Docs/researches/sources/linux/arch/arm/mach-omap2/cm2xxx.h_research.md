# Research: sources/linux/arch/arm/mach-omap2/cm2xxx.h

## Purpose
This header defines OMAP2xxx-specific CM register-address helpers, extra register offsets, and exported OMAP2 CM helper APIs. It specializes the shared OMAP2/3 CM layer for OMAP2420 and OMAP2430.

## Important APIs/Data Structures
The key macros are `OMAP2420_CM_REGADDR()`, `OMAP2430_CM_REGADDR()`, OMAP2-specific offsets like `OMAP24XX_CM_FCLKEN2` and `OMAP24XX_CM_IDLEST4`, and the `OMAP24XX_CM_IDLEST_VAL` semantic constant. Exported APIs include `omap2xxx_cm_set_dpll_disable_autoidle()`, `omap2xxx_cm_set_dpll_auto_low_power_stop()`, `omap2xxx_cm_fclks_active()`, `omap2xxx_cm_mpu_retention_allowed()`, `omap2xxx_cm_get_core_clk_src()`, `omap2xxx_cm_get_core_pll_config()`, `omap2xxx_cm_set_mod_dividers()`, and `omap2xxx_cm_init()`.

## Control Flow
There is no implementation here, but the declarations show the file’s role: it exposes OMAP2-specific runtime helpers on top of the generic CM backend and register map.

## Dependencies
It includes `prcm-common.h` and `cm2xxx_3xxx.h`, so it layers OMAP2-specific details atop the shared OMAP2/3 CM definitions.

## Integration Points
`cm2xxx.c` implements the declared helpers. OMAP2 PM and clock code includes this header to query active clocks, DPLL state, and retention eligibility or to program dividers.

## Risks
The file mixes address macros, field semantics, and public APIs. If the OMAP2-specific `IDLEST` meaning or extra register offsets drift from hardware, the implementation in `cm2xxx.c` will behave incorrectly while the interface still looks valid.

## Test/Build Signals
Successful compilation of `cm2xxx.c` and its callers is the build signal. Runtime confidence comes from correct OMAP2 clock status reads, divider programming, and retention policy decisions.
