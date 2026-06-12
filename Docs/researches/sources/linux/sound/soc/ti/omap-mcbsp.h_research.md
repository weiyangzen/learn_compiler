# Research: sources/linux/sound/soc/ti/omap-mcbsp.h

## Purpose
This public McBSP header exposes clock-source IDs, divider IDs, and the sidetone-control registration API needed by OMAP machine drivers.

## Important APIs/Data Structures
`enum omap_mcbsp_clksrg_clk` names the sample-rate-generator clock sources: internal FCLK, external CLKS, internal ICLK, external CLKX, and external CLKR. `enum omap_mcbsp_div` currently exposes `OMAP_MCBSP_CLKGDV`. `omap_mcbsp_st_add_controls()` lets a machine driver add sidetone mixer controls for a supported McBSP port.

## Control Flow
The header has no executable control flow. Its IDs are consumed by `snd_soc_dai_set_sysclk()` and `snd_soc_dai_set_clkdiv()` calls in board drivers, then interpreted by `omap-mcbsp.c`.

## Dependencies
It includes `sound/dmaengine_pcm.h`, though the visible API is mostly DAI clock/divider definitions and the sidetone helper prototype.

## Integration Points
Board files such as N810, RX-51, OSK5912, OMAP3 Pandora, and OMAP/TWL4030 include this header to configure McBSP clocks or sidetone. `omap-mcbsp.c` implements the clock and divider semantics.

## Risks
The enum values are ABI between machine drivers and the McBSP CPU DAI; changing them would misroute clock configuration. Only one divider is defined, so callers must not assume broader divider support.

## Test/Build Signals
Compile success of machine drivers is the primary signal. Runtime validation appears when `snd_soc_dai_set_sysclk()` and `snd_soc_dai_set_clkdiv()` succeed for board-specific clock paths.
