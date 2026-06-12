# Research: sources/linux/sound/soc/rockchip/rockchip_i2s.c

## Purpose
This file implements the Rockchip I2S ASoC CPU DAI/controller driver for multiple Rockchip SoCs. It provides playback and/or capture through DMAEngine PCM, supports 2-8 channels, common PCM formats, master/slave clocking, and optional GRF-based IO direction control.

## Important APIs/Data Structures
`struct rk_i2s_dev` holds clocks, DMA data, regmap, optional GRF regmap, stream start flags, master-mode state, bclk ratio, spinlock, and optional pinctrl states. `struct rk_i2s_pins` describes GRF bit placement for IO direction. ASoC callbacks are in `rockchip_i2s_dai_ops`; the regmap policy is in `rockchip_i2s_regmap_config`.

## Control Flow
Probe allocates device state, looks up optional GRF and SoC pin metadata, enables `i2s_hclk`, gets `i2s_clk`, maps registers, initializes regmap, configures optional `bclk_on`/`bclk_off` pinctrl, enables runtime PM, builds a DAI descriptor from `dma-names`, registers component/DAI, and registers DMAEngine PCM. Format setup writes master/slave, polarity, and I2S/left/right/DSP frame mode bits. `hw_params` computes dividers in master mode, writes sample width/channel count, sets FIFO DMA watermarks, and may update GRF IO direction. Trigger starts/stops TX/RX DMA and transfer bits with locking so paired streams stop only after both directions are inactive.

## Dependencies
The driver depends on clk, regmap, runtime PM, syscon GRF, pinctrl, DMAEngine PCM, ASoC DAI/component APIs, and register definitions in `rockchip_i2s.h`. Device tree must provide registers, clocks, DMA names/channels, and optionally `rockchip,grf`, channel limits, and pinctrl states.

## Integration Points
It registers platform driver `rockchip-i2s`, component `rockchip-i2s`, and a dynamically populated DAI. Machine drivers such as RK3288, RK3399 GRU, MAX98090, and RT5645 point their CPU DAI phandles at this controller. Runtime PM caches registers and disables MCLK while suspended.

## Risks
TX and RX are intentionally started together in the transfer register, so trigger sequencing relies on `tx_start`/`rx_start` state. GRF IO direction is inferred from TX channel count and can be wrong if board routing differs. The default bclk ratio is 64 unless machine code overrides it. Pinctrl failures for optional bclk states affect clock pin power behavior. Divider programming uses rounded MCLK/BCLK ratios and does not explicitly validate hardware divider bounds.

## Test/Build Signals
Build requires `SND_SOC_ROCKCHIP_I2S` and DMAEngine PCM. Runtime signals include successful DMA data attachment for `tx`/`rx`, stable start/stop without `fail to clear`, correct MCLK from machine `set_sysclk`, and valid playback/capture at 2/4/6/8 channels where hardware permits.
