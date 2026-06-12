# Research: sources/linux/sound/soc/rockchip/rockchip_spdif.c

## Purpose
This file implements the Rockchip S/PDIF transmitter ASoC CPU DAI driver for several Rockchip SoCs. It configures channel status words, data width, BMC clock division, DMA playback, runtime PM clock handling, and a regmap-backed MMIO interface.

## Important APIs/data structures
`enum rk_spdif_type` distinguishes SoC variants, with RK3288 needing GRF setup. `struct rk_spdif_dev` stores `dev`, `mclk`, `hclk`, playback DMA data, and regmap. The DAI operations are `rk_spdif_set_sysclk`, `rk_spdif_dai_probe`, `rk_spdif_hw_params`, and `rk_spdif_trigger`. The DAI supports two-channel playback at 8 kHz through 192 kHz with 16, 20, 24, or 32-bit PCM formats.

## Control flow
Probe obtains match data, optionally selects the RK3288 8-channel hardware path through `rockchip,grf`, allocates state, gets `hclk` and `mclk`, maps registers, initializes regmap with `hclk`, fills playback DMA data at `SPDIF_SMPDR`, enables runtime PM, registers dmaengine PCM, and registers the component/DAI. `set_sysclk` applies the requested mclk rate. `hw_params` creates IEC958 consumer channel status bytes, writes duplicated channel-status frames, enables channel status, computes a 128fs BMC divider from `mclk`, chooses valid data width/justification, clears MCLK-domain logic, and updates `SPDIF_CFGR`. Trigger enables or disables DMA and starts/stops TX.

## Dependencies
The driver depends on ASoC, dmaengine PCM, `snd_pcm_create_iec958_consumer_hw_params`, clocks, runtime PM, regmap, optional syscon GRF access, and `rockchip_spdif.h`.

## Integration points
It binds to Rockchip SPDIF compatible strings from RK3066 through RK3568 and exposes a `rockchip-spdif` component/DAI. Machine drivers provide the CPU DAI link and may call `set_sysclk` before stream configuration.

## Risks
The BMC divider uses the current mclk rate, so missing or inaccurate `set_sysclk` calls can produce incorrect S/PDIF timing. The RK3288 GRF phandle is mandatory for that variant. Only playback is exposed. The clear-before-format-change delay is small but important for avoiding channel swaps.

## Test/build signals
Build requires the Rockchip SPDIF driver, regmap, dmaengine PCM, and S/PDIF PCM helpers. Runtime signals include successful DAI registration, valid `aplay` playback at supported rates/formats, correct IEC958 channel status on a receiver, and no clock-enable or regcache-sync failures during PM transitions.
