# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-hostless.c

## Purpose
Registers MT8186 hostless DAIs and DAPM routes for internal audio paths that do not use a normal CPU memory-interface endpoint as the main data source or sink. These include ADDA loopback, FM routing, SRC loopback/barge-in, AAudio HW gain/SRC paths, and backend-only UL DAIs.

## Important APIs/Data Structures
- `mt8186_hostless_hardware` defines hostless PCM constraints, mmap/interleaved flags, period limits, and buffer size.
- `mtk_dai_hostless_routes[]` connects hostless streams to ADDA, I2S, Connsys I2S, HW gain, SRC, and UL widgets.
- `mtk_dai_hostless_startup()` applies hardware parameters and constrains periods to integers.
- `mtk_dai_hostless_driver[]` defines hostless DAI drivers for loopback, FM, SRC_1, SRC_Bargein, UL1/UL2/UL3/UL5/UL6, HW Gain AAudio, and SRC AAudio.
- `MTK_HOSTLESS_RATES` and `MTK_HOSTLESS_FORMATS` define the common supported rates and formats.
- `mt8186_dai_hostless_register()` attaches hostless DAIs and routes to the AFE sub-DAI list.

## Control Flow
Registration allocates one `mtk_base_afe_dai`, links it into `afe->sub_dais`, and points it at the static hostless DAI and route tables. When a hostless PCM stream starts, startup installs the hostless hardware constraints and enforces integer period counts. Routing is then driven by ALSA DAPM graph activation rather than by custom trigger logic in this file.

## Dependencies
- `mt8186-afe-common.h` for DAI IDs and base AFE types.
- ALSA SoC DAI, DAPM, and PCM hardware constraint APIs.
- The route names must match widgets exported by ADDA, I2S, HW gain, SRC, Connsys I2S, and memif-related MT8186 modules.

## Integration Points
- Called from the platform driver's sub-DAI registration callback list.
- Hostless routes bridge otherwise separate DAI modules, for example Connsys I2S to HW gain to ADDA/I2S output, or I2S0 through SRC for barge-in.
- Backend UL DAIs provide capture-facing endpoints for hostless internal routes.

## Risks
- Route strings are the main integration contract; typo or widget rename in another DAI file breaks hostless graph activation without compile-time errors.
- Hardware constraints are broad and shared across all hostless DAIs, so one path's limits may not exactly match every internal block.
- The file has no custom clock or register programming; it assumes connected DAPM widgets in other modules perform the needed hardware setup.

## Test/Build Signals
- Build signal is successful compilation with all referenced DAI IDs.
- Runtime signal is that all hostless DAIs appear in the combined AFE component and DAPM can resolve every route endpoint.
- Functional validation should exercise ADDA loopback, FM path, SRC path, barge-in path, AAudio HW gain/SRC path, and backend UL capture streams.
