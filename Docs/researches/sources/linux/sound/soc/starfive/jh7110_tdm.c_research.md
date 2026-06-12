# Research: sources/linux/sound/soc/starfive/jh7110_tdm.c

## Purpose
`jh7110_tdm.c` implements the StarFive JH7110 TDM ASoC DAI for playback and capture. It programs TDM frame format, slot scaling, master/slave mode, clock source, DMA parameters, and generic DMAengine PCM support.

## Important APIs/Data Structures
- `struct jh7110_tdm_dev` stores MMIO base, six clocks, reset array, protocol mode fields, TX/RX channel configs, samplerate/PCM clock, DMA data, and saved registers.
- `struct tdm_chan_cfg` stores FIFO threshold, word length, slot scale, slot length, justification, and enable state per direction.
- DAI ops include `.startup`, `.hw_params`, `.trigger`, `.set_fmt`, and `.probe`.
- `jh7110_dmaengine_pcm_config` defines custom PCM buffer/period limits for DMAengine PCM.

## Control Flow
Probe maps registers, obtains clocks and resets, initializes defaults and DMA addresses, registers the component/DAI, registers DMAengine PCM, and enables runtime PM. Runtime resume enables all clocks, deasserts resets, and selects `tdm_ext` as parent for `tdm`. `set_fmt` records master/slave mode and writes global clock-polarity/sync fields. `hw_params` computes `pcmclk` from channels, sample rate, and sample width, validates S16/S32 and supported channel counts, updates TX or RX config and DMA width, writes channel config plus sync divider, and saves direction context. Trigger start enables global and TX/RX direction bits; trigger stop clears the direction bit.

## Dependencies
The driver depends on clock/reset arrays, runtime PM, DMAengine PCM, ASoC DAI APIs, and a platform device compatible with `starfive,jh7110-tdm`. It uses a fixed FIFO physical address constant `JH7110_TDM_FIFO`.

## Integration Points
The DAI is named `sf_tdm` and supports playback/capture, one to eight channels, 8 kHz to 48 kHz, S16_LE and S32_LE, with symmetric rates. DMA data is initialized for both playback and capture and then updated per stream format. Machine drivers select CPU/codec clock provider through standard `SND_SOC_DAIFMT_*` flags.

## Risks
The FIFO DMA address is a hard-coded SoC physical address rather than derived from the mapped resource. `syncdiv` validation depends on enum values for slot lengths, so changes to enum encoding could break timing. System resume writes saved registers before `pm_runtime_force_resume()`, which may require clocks to be active on some hardware. Only specific even-ish channel counts are allowed: 1, 2, 4, 6, and 8.

## Test/Build Signals
Build with `CONFIG_SND_SOC_JH7110_TDM`. Runtime tests should cover playback and capture at S16/S32, all supported channel counts, master and slave formats, runtime suspend/resume, DMA buffer-period constraints, and validation that the programmed FIFO address matches the SoC integration.
