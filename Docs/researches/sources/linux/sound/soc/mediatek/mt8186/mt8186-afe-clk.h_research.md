# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-clk.h

## Purpose
Declares MT8186 AFE clock IDs, APLL identifiers, shared register constants, and the public clock-control functions used by the platform and DAI code.

## Important APIs/Data Structures
- `PERI_BUS_DCM_CTRL` gives the infracfg register offset used by runtime resume for audio bus DCM.
- `APLL1_W_NAME` and `APLL2_W_NAME` define widget/clock route names for the two audio PLL families.
- APLL enum values `MT8186_APLL1` and `MT8186_APLL2`.
- The main clock ID enum spans audsys gates, infrastructure clocks, top-level muxes, APLL muxes, I2S/TDM master selections, APLL divider clocks, and `CLK_NUM`.
- Public helpers include clock init, AFE clock/CG enable and disable, APLL enable/disable, APLL lookup by rate/name, audio int bus parent selection, and MCK enable/disable.

## Control Flow
This header has no executable flow. It establishes the ID ordering consumed by `mt8186-afe-clk.c`; every index in `afe_priv->clk[]` depends on this enum matching the implementation's clock-name table.

## Dependencies
- Forward declares `struct mtk_base_afe`.
- Must stay synchronized with `mt8186-afe-clk.c` and any DAI code that passes MCK IDs or APLL names.
- Uses standard kernel integer IDs rather than opaque handles, so array ordering is a direct ABI within this driver slice.

## Integration Points
- Included by the AFE PCM core and DAI files that need clock control.
- APLL widget names integrate with DAPM routes, especially high-rate ADDA clock supplies.
- MCK IDs integrate I2S/TDM code with the topckgen divider clocks.

## Risks
- Reordering enum entries without updating `aud_clks[]` and `mck_div[]` would bind code to the wrong clock.
- The comment that MCK helpers will be replaced by CCF signals technical debt: current callers depend on MT8186-specific helper semantics.
- Name constants are used as string contracts; changing them without updating DAPM routes breaks clock-supply resolution.

## Test/Build Signals
- Build signal is successful compilation of all MT8186 files that include this header.
- Static validation signal is that `CLK_NUM` matches the clock-name table length and `MT8186_MCK_NUM` matches the divider table.
- Runtime signal is successful clock lookup and DAPM clock activation for APLL and MCK users.
