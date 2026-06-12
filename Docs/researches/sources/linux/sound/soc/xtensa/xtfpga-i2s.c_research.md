# Research: sources/linux/sound/soc/xtensa/xtfpga-i2s.c

## Purpose

`xtfpga-i2s.c` implements the Cadence/XTFPGA I2S controller as both an ASoC DAI and a PIO-backed PCM component. It handles playback-only FIFO refills from ALSA buffers, IRQ-driven period elapsed notifications, clock/rate programming, runtime PM, and safe stream pointer lifetime with RCU.

## Important APIs/Data Structures

- `struct xtfpga_i2s` stores device, clock, regmap, MMIO base, current RCU-protected playback substream, selected PIO transfer function, ring-buffer frame pointer, and FIFO level thresholds.
- `xtfpga_pcm_tx_*` generated functions copy mono/stereo 16/32-bit samples from `runtime->dma_area` to the FIFO.
- `xtfpga_i2s_component` provides PCM callbacks: open, close, hw_params, trigger, pointer, and pcm_new.
- `xtfpga_i2s_dai_ops` provides DAI startup, hw_params, and set_fmt.
- `xtfpga_i2s_regmap_config` restricts readable/writeable/volatile registers and uses flat caching.

## Control Flow

Probe maps registers, initializes regmap and clock, sets initial channel/IRQ registers, requests a threaded IRQ, registers the component/DAI, and enables runtime PM. DAI hw_params sets sample resolution, clock rate to `256 * sample_rate`, computes the I2S ratio, and chooses FIFO interrupt threshold based on ALSA period size.

PCM hw_params selects a PIO transfer function based on channel count and sample format. Trigger start resets `tx_ptr`, publishes the substream with `rcu_assign_pointer()`, and refills the FIFO. The threaded IRQ validates interrupt status, updates FIFO-level estimates, calls `snd_pcm_period_elapsed()` for running streams, refills the FIFO, and enables or masks interrupts based on level/underrun state. Close calls `synchronize_rcu()` so IRQ-side PIO cannot use a freed substream.

## Dependencies

The driver depends on clocks, MMIO, regmap-mmio, platform IRQ/resources, runtime PM, RCU, ALSA SoC/PCM APIs, and OF matching for `cdns,xtfpga-i2s`.

## Integration Points

The DAI supports I2S, normal bit/frame polarity, and bit/frame provider mode (`SND_SOC_DAIFMT_BP_FP`). `xtfpga_i2s_startup()` stores the controller pointer as DAI DMA data even though transfers are PIO, allowing the component open path to retrieve it. A board/card driver must connect this DAI to a codec.

## Risks

FIFO level is an estimate intentionally biased high; wrong threshold logic can cause stalls or underruns. The PIO refill loop writes channel 0 twice for stereo path offsets through the same FIFO register, relying on hardware sequencing. Only playback is implemented. Runtime PM must leave the clock enabled whenever registers are accessed. RCU protects substream lifetime but does not serialize all scalar fields such as `tx_fn` and FIFO thresholds outside stream setup ordering.

## Test/Build Signals

Runtime validation includes successful probe with MMIO, IRQ, and clock resources; accepted S16_LE/S32_LE mono/stereo playback at 8-96 kHz; DAI format rejection for unsupported modes; threaded IRQ activity with period elapsed callbacks; underrun debug messages under starvation; and runtime suspend/resume clock toggling.
