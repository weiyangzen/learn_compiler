# Research: sources/linux/sound/soc/fsl/fsl_spdif.c

## Purpose

This file implements the Freescale/NXP S/PDIF ALSA SoC CPU DAI driver. It handles S/PDIF playback and capture, IEC958 channel status controls, user/Q subcode capture, RX sample-rate measurement, bypass mode, raw capture mode on supported SoCs, clock source/divider selection, DMA setup, interrupts, and runtime PM.

## Important APIs/Data Structures

- `struct fsl_spdif_soc_data` captures SoC differences: i.MX integration, shared root clock policy, raw capture support, 192-bit C-channel support, IRQ count, DMA burst sizes, and supported TX formats.
- `struct spdif_mixer_control` stores IEC958 TX status bytes, double-buffered U/Q subcode buffers, positions, ready buffer index, and a spinlock for control access.
- `struct fsl_spdif_priv` is the main driver state: SoC data, mixer control, copied DAI driver, sound card/kcontrol pointers, regmap, DPLL lock state, clock tables, DMA params, cached SRPC value, bypass flag, and PLL clock handles.
- DAI ops are `fsl_spdif_dai_probe`, `fsl_spdif_startup`, `fsl_spdif_hw_params`, `fsl_spdif_trigger`, and `fsl_spdif_shutdown`.
- Mixer controls expose IEC958 playback/capture status, subcode and Q-subcode capture, RX/TX V-bit state, RX sample rate, bypass mode, user sync mode, and optional raw capture mode.
- Regmap callbacks define readable, volatile, and writeable S/PDIF registers.

## Control Flow

Probe copies the base DAI template, applies SoC-specific TX formats, maps registers, initializes regmap, requests one or more IRQs, obtains `rxtx0` through `rxtx7`, selects `rxtx5` as `sysclk` and `rxtx1` as RX clock, gets `core` and optional `spba` clocks, initializes PLL clock handles, initializes control defaults, fills DMA addresses for `STL` and `SRL`, enables PM runtime, registers `imx_pcm_dma`, and registers the component/DAI.

Startup soft-resets the hardware on first active stream, disables interrupts, configures TX or RX FIFO behavior, and powers the module up. For playback, `hw_params` reparents the root clock if allowed, probes the best TX clock/divider with `fsl_spdif_probe_txclk`, programs `STC`, updates IEC958 sample-rate/channel-status bits, and writes channel status registers. For capture, it configures SRPC RX clock/gain. Trigger enables/disables selected interrupts and DMA bits and clears TX data registers on stop. Shutdown disables stream-specific FIFO/clock settings and powers the block down when both directions are inactive. Runtime suspend caches SRPC, disables interrupts and clocks, and switches regmap to cache-only; resume enables clocks, restores SRPC fields, and syncs regcache.

## Dependencies

The driver uses Linux regmap, common clock, platform resources/IRQs, PM runtime, bit reversal, and ALSA SoC/dmaengine APIs. It depends on `fsl_spdif.h` for register definitions, `fsl_utils.h` for PLL parent helpers, and `imx-pcm.h` for i.MX DMA PCM registration. IEC958 constants come from ALSA headers.

## Integration Points

Device tree compatible strings select SoC data for i.MX35, VF610, i.MX6SX, i.MX8QM, i.MX8MM, and i.MX8ULP. Machine drivers see a stereo playback/capture DAI with S/PDIF rates and formats. ALSA userspace interacts through IEC958 controls, RX rate notification, raw capture mode, and bypass mode. DMA channels use DAI DMA data initialized in `fsl_spdif_dai_probe`. Clock tree integration is important for `rxtx*`, `core`, `spba`, and optional PLL parent clocks.

## Risks

Clock probing accepts small deviations and depends on all `rxtx*` clocks being present and meaningful. Shared-root-clock SoCs intentionally avoid changing root rate, so available rates can depend on external configuration. U/Q subcode handling uses small position counters and double buffers; overflow or sync loss returns `-EAGAIN` or drops buffers. Bypass mode mutates PCM substream counts and is rejected while streams are active. Raw capture mode changes advertised capture formats at runtime. The 8ULP 192-bit C-channel path writes a non-obvious register due to a documented hardware bug, making refactors risky. Runtime PM cache-only state requires controls and stream paths to access registers only while clocks are available.

## Test/Build Signals

Build signals require S/PDIF, ASoC, imx-pcm DMA, regmap, clock, and PM runtime support. Runtime validation should cover playback at all supported TX rates, capture lock/unlock and RX sample-rate reporting, IEC958 channel status get/put, V-bit controls, U/Q subcode reads, bypass mode transitions while idle, raw capture mode on i.MX8MM, suspend/resume, and multi-IRQ SoCs. Useful log signals include soft reset failures, missing `rxtx*` or core clocks, TX clock divisor debug output, DPLL lock notifications, symbol errors, and FIFO resync/under-overrun messages.
