# Research: sources/linux/sound/soc/pxa/pxa-ssp.c

## Purpose
This file implements the PXA SSP ASoC DAI using the PXA SSP hardware library and PXA2xx PCM DMA helpers. It supports I2S and DSP modes, TDM/network slots, internal/external/audio clocks, suspend/resume register save/restore, and dynamic DMA data allocation per stream.

## Important APIs/data structures
`struct ssp_priv` stores the requested SSP device, optional external clock, sysclk, cached DAI format, and PM register snapshots. DAI ops include probe/remove, startup/shutdown, trigger, hw_params, set_sysclk, set_fmt, set_tdm_slot, and set_tristate. `pxa_ssp_clock_modes[]` maps common rates to audio PLL/divider settings.

## Control flow
DAI probe requests an SSP by DT `port` phandle or legacy numeric ID, optionally gets `extclk`, and stores private data. Startup enables SSP clocks, disables hardware for clean configuration, enables extclk, and allocates DMA data. `hw_params` sets DMA width, configures DAI format when needed, programs sample size, selects PLL/dividers or external SCR, adjusts PSP timing for I2S, and validates TDM slot setup in network mode. Trigger toggles TSRE/RSRE and SSP enable state. Shutdown frees DMA data and disables clocks.

## Dependencies
Dependencies include `linux/pxa2xx_ssp.h`, `sound/pxa2xx-lib.h`, dmaengine PCM, ASoC, clocks, OF, and local `pxa-ssp.h`.

## Integration points
The platform driver name is `pxa-ssp-dai` and OF compatible is `mrvl,pxa-ssp-dai`. The component uses PXA2xx PCM callbacks for PCM operations. Machine drivers configure clock source, DAI format, and optional TDM slots.

## Risks
Network/TDM mode requires an active slot mask; otherwise `hw_params` fails. Some clock/divider code is hardware-generation-specific and handles PXA25x/PXA3xx differently. The source contains a suspicious fallback path that retries `pxa_ssp_set_pll(priv, bclk)` rather than the table PLL value, which may be intentional in this snapshot but merits review.

## Test/build signals
Build needs PXA SSP and PXA2xx audio libraries. Runtime validation should cover DT and legacy probe, external clock mode, audio PLL mode, I2S 16/32-bit playback/capture, DSP_A/B TDM slots, suspend/resume, and DMA channel naming `tx`/`rx`.
