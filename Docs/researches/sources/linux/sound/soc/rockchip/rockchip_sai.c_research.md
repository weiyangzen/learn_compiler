# Research: sources/linux/sound/soc/rockchip/rockchip_sai.c

## Purpose
This file implements the Rockchip SAI ASoC CPU DAI driver for `rockchip,rk3576-sai`. It exposes playback and/or capture streams based on `dma-names`, configures SAI registers through regmap, registers a dmaengine PCM, and provides ALSA controls for mono, loopback, path selection, sync selection, and per-stream wait time.

## Important APIs/data structures
The central state is `struct rk_sai_dev`, which stores clocks, resets, regmap, DMA data, active substreams, lane routes, version, TDM state, master/slave state, and `xfer_lock`. DAI operations include `rockchip_sai_set_fmt`, `rockchip_sai_hw_params`, `rockchip_sai_prepare`, `rockchip_sai_trigger`, `rockchip_sai_startup`, `rockchip_sai_shutdown`, `rockchip_sai_set_tdm_slot`, and `rockchip_sai_set_sysclk`. `rockchip_sai_controls` exports mixer controls backed by `SAI_MONO_CR`, `SAI_PATH_SEL`, and `SAI_LOOPBACK_LR`.

## Control flow
Probe allocates state, acquires optional reset controls, maps MMIO, initializes regmap, optionally requests an IRQ, acquires `mclk` and enabled `hclk`, reads the hardware version, initializes the DAI from DMA names, parses route properties, enables runtime PM, registers dmaengine PCM and the component, then autosuspends and disables `hclk`. Format setup programs polarity, frame pulse mode, master/slave state, and data justification. `hw_params` validates lanes, programs sample width, slot width, slots per lane, frame width, and master-mode clock divider. `prepare` enables clocks/frame sync and error detection. Trigger starts/stops DMA and stream bits. The ISR detects TX underrun, RX overrun, frame sync error, and frame sync lost, then clears/masks interrupts and stops affected PCM streams.

## Dependencies
The driver depends on Linux ASoC, dmaengine PCM, regmap, runtime PM, clocks, resets, DT properties, and the register definitions in `rockchip_sai.h`.

## Integration points
It binds through OF, creates a CPU DAI named `rockchip-sai`, reads `rockchip,sai-rx-route` and `rockchip,sai-tx-route`, and uses `dma-names` values `tx` and `rx` to decide stream availability. Machine drivers connect to this DAI and call standard ASoC format, TDM, sysclk, and trigger callbacks.

## Risks
Clock and stream gating are sensitive to `xfer_lock` and version-specific idle bits. TDM and non-TDM lane arithmetic can reject valid-looking configurations if DT lane counts are too small. `clk_set_rate` must provide an mclk close to the calculated BCLK multiple. Route arrays are limited to four lanes. In slave mode, frame-sync timeout assumes CRU SCLK equals the external SCLK.

## Test/build signals
Build requires `CONFIG_SND_SOC_ROCKCHIP`-style Rockchip ASoC coverage plus this driver and `CONFIG_SND_DMAENGINE_PCM`. Runtime signals are successful component registration, valid `aplay`/`arecord` startup, absence of underrun/overrun/frame-sync warnings, and register programming visible through dynamic debug or regmap tracing.
