# Research: sources/linux/arch/arm/mach-omap2/mcbsp.c

## Purpose
Supplies OMAP3-specific platform-data wiring for McBSP audio blocks, specifically a callback that can force the interface clock to stay ungated for sidetone-related quirks.

## Important APIs/Data Structures
- `static int omap3_mcbsp_force_ick_on(struct clk *clk, bool force_on)` toggles clock idle denial/allowance.
- `void __init omap3_mcbsp_init_pdata_callback(struct omap_mcbsp_platform_data *pdata)` installs the callback into platform data.

## Control Flow
Callers hand in `omap_mcbsp_platform_data` during init. If the pointer is valid, `omap3_mcbsp_init_pdata_callback()` stores `omap3_mcbsp_force_ick_on` into `pdata->force_ick_on`. Runtime users of that callback later call into `omap2_clk_deny_idle()` or `omap2_clk_allow_idle()` depending on whether sidetone or another quirk needs the interface clock continuously enabled.

## Dependencies
- Linux clock framework and TI OMAP clock helpers from `clock.h`.
- McBSP platform-data definition from `linux/platform_data/asoc-ti-mcbsp.h`.
- OMAP3 clock-module headers document the background erratum/quirk context.

## Integration Points
- Used by board or device-creation code that prepares McBSP platform data.
- Bridges generic ASoC McBSP code to OMAP3-specific clock-idle control.

## Risks
- The file documents an unresolved FIXME around runtime ICLK autoidle control; this callback is a narrow workaround, not a full policy layer.
- If callers forget to install the callback, sidetone-related failures may appear as runtime audio issues rather than obvious init-time errors.

## Test/Build Signals
- `__init` on the platform-data setup function shows intended one-time boot wiring.
- Very small source with no direct logs or tests; correctness is mainly observed through McBSP runtime behavior on OMAP3 systems.
