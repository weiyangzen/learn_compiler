# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-afe-clk.h

## Purpose
This header declares the MT8183 AFE clock-control interface shared by the AFE core and DAI implementations. It gives callers stable names for APLL DAPM widgets and function prototypes for base clocks, APLLs, and MCLK control.

## Important APIs and data structures
The header defines `APLL1_W_NAME` and `APLL2_W_NAME`, matching the DAPM supply widget names used by I2S and TDM routing. It defines APLL IDs `MT8183_APLL1` and `MT8183_APLL2`. It forward-declares `struct mtk_base_afe` and exposes initialization, runtime clock enable/disable, APLL enable/disable, APLL lookup, and MCLK enable/disable APIs.

## Control flow
There is no runtime control flow in the header. Its prototypes support the flow where `mt8183-afe-pcm.c` initializes and toggles base clocks, while DAI files ask for APLL/MCLK selection during DAPM events or `set_sysclk()` handling.

## Dependencies
The header depends only on a forward declaration of `struct mtk_base_afe`. Implementations and callers must include the common AFE definitions and register definitions separately when they dereference AFE state or program hardware.

## Integration points
`mt8183-dai-i2s.c` and `mt8183-dai-tdm.c` use `APLL1_W_NAME`, `APLL2_W_NAME`, APLL lookup helpers, and MCLK APIs. `mt8183-afe-pcm.c` uses the base clock initialization and runtime clock APIs.

## Risks
The APLL widget name macros are string contracts; changing them requires updating DAPM route names in DAI sources. The API accepts integer IDs and rates without type-level range enforcement, so callers must pass valid MCLK/APLL IDs.

## Test and build signals
Build signals are successful compilation of the MT8183 AFE aggregate with all callers resolving these prototypes. Runtime evidence is indirect: I2S/TDM DAPM routes can enable the right APLL widget and MCLK without unresolved symbol or invalid-id failures.
