# Research: sources/linux/sound/soc/renesas/dma-sh7760.c

## Purpose

`dma-sh7760.c` implements the SH7760 “camelot” DMABRG PCM component used by legacy SuperH audio. It provides ALSA PCM buffer constraints, DMABRG interrupt handling, DMA start/stop programming, and pointer reporting for two audio units.

## Important APIs/Data Structures

- `struct camelot_pcm` stores MMIO base, IRQ base, playback/capture substreams, period size, and current period state.
- `cam_pcm_data[2]` hardcodes the two DMABRG audio units.
- `camelot_pcm_hardware` constrains buffers to two periods with a large minimum period.
- Component callbacks implement open/close, `hw_params`, prepare, trigger, pointer, and `pcm_new`.

## Control Flow

Open installs DMABRG half/full interrupt callbacks for playback or capture. `hw_params` records period size. Prepare writes DMA base and transfer count registers. Trigger starts or stops playback/capture by setting DMABRG control bits. IRQ callbacks toggle the current half-buffer period and call `snd_pcm_period_elapsed()`. Close frees IRQs.

## Dependencies

The driver depends on SuperH `dmabrg` IRQ APIs, direct MMIO register access, ASoC component PCM callbacks, and platform device name `sh7760-pcm-audio`.

## Integration Points

The component is selected by `SND_SOC_PCM_SH7760` and used by SH7760 board/CPU DAI drivers as the PCM platform.

## Risks

The driver notes little-endian-only behavior. It uses hardcoded physical MMIO addresses and continuous DMA buffers rather than device DMA mapping. Pointer reporting intentionally avoids hardware counters and reports only the toggled half-buffer, which is coarse but avoids observed hardware timing issues.

## Test/Build Signals

Build requires SH7760/DMABRG support. Runtime signals include successful IRQ reservation, two-period playback/capture without underrun storms, and stable pointer/period callbacks under load.
