# Research: sources/linux/drivers/media/i2c/ccs-pll.h

## Purpose
This header defines the data contract for the generic MIPI CCS/SMIA/SMIA++ PLL calculator, including bus types, feature flags, calculated branch structures, limit structures, and the exported calculation function.

## Important APIs/data structures
- `CCS_PLL_BUS_TYPE_CSI2_DPHY` and `CCS_PLL_BUS_TYPE_CSI2_CPHY` identify the supported CSI-2 physical bus models.
- `CCS_PLL_FLAG_*` values describe implementation constraints such as per-lane OP pixel clocks, even multipliers, no OP clocks, lane-speed model, external input divider flexibility, flexible OP pixel division, FIFO derating/overrating, dual PLLs, and DDR OP clocks.
- `struct ccs_pll_branch_fr` describes a branch front end: pre-PLL divisor, multiplier, PLL input frequency, and PLL output frequency.
- `struct ccs_pll_branch_bk` describes a branch back end: system/pixel dividers and resulting frequencies.
- `struct ccs_pll` contains input bus, lane, bpp, binning, scaling, flag, link-frequency, and external-clock fields plus output VT/OP branch data and pixel rates.
- `struct ccs_pll_branch_limits_fr`, `struct ccs_pll_branch_limits_bk`, and `struct ccs_pll_limits` describe sensor-specific legal ranges.
- `ccs_pll_calculate()` is the public helper implemented in `ccs-pll.c`.

## Control flow
The header has no executable control flow except declarations. Callers populate `struct ccs_pll` input fields and `struct ccs_pll_limits`, call `ccs_pll_calculate()`, and then program sensor registers from the output branch structures.

## Dependencies
It includes `<linux/bits.h>` for `BIT()` and forward-declares `struct device`. It relies on kernel integer typedefs such as `u8`, `u16`, and `u32` being available through included kernel headers in normal build contexts.

## Integration points
The header is included by the CCS PLL implementation and by CCS/SMIA sensor drivers. The `ccs/Kconfig` file selects `VIDEO_CCS_PLL` for the generic CCS sensor driver, making this helper available to that driver family.

## Risks
Inputs and outputs share one `struct ccs_pll`, so callers must initialize input fields and ignore output fields until success. Flag combinations encode hardware capabilities and change the meaning of branch limits; mismatched flags can produce rejected modes or incorrect clocks. All frequencies are integer Hertz values, while `link_freq` is a CSI-2 link frequency, so unit consistency is critical.

## Test/build signals
Build validation comes from consumers compiling against the structure fields and function declaration. Runtime validation is successful PLL calculation for supported sensor modes and output branch values that fit all declared min/max limits.
