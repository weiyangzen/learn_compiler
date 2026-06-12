# Research: sources/linux/sound/soc/rockchip/rockchip_pdm.c

## Purpose
This file implements the Rockchip PDM capture controller as an ASoC DAI with DMAEngine PCM support. It configures PDM clocks, decimation/sample-rate controls, high-pass filtering, channel paths, and capture DMA.

## Important APIs/Data Structures
`struct rk_pdm_dev` holds device, clocks, regmap, capture DMA data, optional reset, and hardware version. `enum rk_pdm_version` selects RK3229, RK3308-style, or RV1126-style behavior. Clock helper tables `clkref[]` and `ds_ratio[]` drive `get_pdm_clk()` and decimation ratio selection. ASoC operations are `rockchip_pdm_set_fmt`, `rockchip_pdm_hw_params`, `rockchip_pdm_trigger`, and `rockchip_pdm_dai_probe`.

## Control Flow
Probe identifies hardware version from OF match data, gets optional reset for RK3308-style hardware, maps registers, initializes regmap, fills capture DMA FIFO address, gets `pdm_clk` and `pdm_hclk`, enables runtime PM, registers the capture-only DAI/component, stops RX, parses optional `rockchip,path-map`, and registers DMAEngine PCM. `hw_params` selects a feasible PDM source clock, programs fractional dividers for RK3308/RV1126 variants, sets CIC or downsample ratio, enables HPF and clock, configures left-justified mode where supported, writes sample width/channel path bits, and sets DMA read watermark. Trigger starts or stops RX/DMA for capture commands.

## Dependencies
The driver depends on clk, reset, regmap, runtime PM, rational approximation helpers, DMAEngine PCM, ASoC, and register definitions in `rockchip_pdm.h`. Device tree must provide compatible, registers, clocks, DMA channel, and optionally `rockchip,path-map`.

## Integration Points
It registers platform driver/component `rockchip-pdm`, exposing capture stream `Capture` with 2-8 channels and 8 kHz through 192 kHz. Machine drivers connect DMIC codec links to this PDM CPU DAI. Runtime PM toggles both clocks, and system sleep marks regcache dirty before resume sync.

## Risks
Clock selection depends on `clk_round_rate()` matching table values or falling back to a signoff clock; boards with limited clock parents may fail `hw_params`. Fractional divider changes reset the block, so active-stream transitions need care. `rockchip,path-map` must have exactly four entries when present and values below four. Playback `hw_params` is ignored because the DAI is capture-only.

## Test/Build Signals
Build requires `SND_SOC_ROCKCHIP_PDM`, `RATIONAL`, and DMAEngine PCM. Runtime signals include successful clock enable, no invalid path-map errors, accepted capture formats/rates/channels, correct DMA period callbacks, and clean regcache sync across suspend/resume.
