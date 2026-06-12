# Research: sources/linux/sound/soc/rockchip/rockchip_i2s_tdm.c

## Purpose
This file implements the newer Rockchip I2S/TDM ASoC controller driver. It supports separate TX/RX master clocks, TDM slot configuration, optional synchronized TX/RX clock modes, DMAEngine PCM, GRF-based clock/path routing, and SoC-specific reset/clock setup.

## Important APIs/Data Structures
`struct rk_i2s_tdm_dev` stores clocks, regmap, GRF, reset controls, DMA data, SoC match data, TDM/frame configuration, TRCM mode, route arrays, stream refcount, and DAI capabilities. `struct rk_i2s_soc_data` and `struct txrx_config` describe SoC-specific soft-reset and GRF clock-routing details. ASoC operations include `set_fmt`, `hw_params`, `trigger`, `set_sysclk`, `set_tdm_slot`, and `set_bclk_ratio`.

## Control Flow
Probe parses TRCM sync properties, builds the DAI from `dma-names`, gets GRF/resets/clocks, maps registers, fills DMA addresses, parses optional TX/RX route arrays, enables clocks, configures DMA thresholds and TRCM bits, applies SoC GRF init, registers the component, and registers DMAEngine PCM. Format setup programs master/slave, polarity, normal I2S/left/right/DSP modes, and TDM frame-shift/FSYNC fields when TDM mode is active. `hw_params` selects the relevant TX/RX clock, sets or defaults MCLK, computes BCLK/LRCK dividers from `frame_width`, writes format/channel bits, and applies IO multiplex checks. Trigger starts/stops TX/RX either independently or through synchronized refcounted TXRX control when TRCM is enabled.

## Dependencies
The driver depends on clk, reset, syscon/regmap, runtime PM, DMAEngine PCM, ASoC, and register definitions in `rockchip_i2s_tdm.h`. Device tree provides compatible-specific match data, clocks `hclk`, `mclk_tx`, `mclk_rx`, DMA names, optional resets `tx-m`/`rx-m`, optional `rockchip,grf`, TRCM flags, IO multiplex flag, and path-route arrays.

## Integration Points
It registers platform driver `rockchip-i2s-tdm` and component of the same name. Machine drivers bind through CPU DAI phandles and may call `set_sysclk`, `set_bclk_ratio`, or `set_tdm_slot`. SoC-specific match data covers PX30, RK1808, RK3308, RK3568, RK3588, and RV1126-compatible variants.

## Risks
Synchronized reset has a documented race because the reset framework lacks an atomic bulk reset API. TRCM modes require GRF support for non-TXRX configurations. IO multiplex validation limits combined TX/RX channels and depends on route properties being exactly four entries when present. Static route arrays reject duplicate or out-of-range lane mappings. MCLK defaults to 256fs if machine code does not call `set_sysclk`, which may not suit all codecs.

## Test/Build Signals
Build requires `SND_SOC_ROCKCHIP_I2S_TDM`. Runtime signals include successful path parsing, no invalid TRCM configuration, correct GRF writes for TX-only/RX-only modes, stable register cache sync across PM, valid TDM slot/frame-width behavior, and no `clear failed` reset warnings during stop.
