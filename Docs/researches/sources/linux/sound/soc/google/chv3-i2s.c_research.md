# Research: sources/linux/sound/soc/google/chv3-i2s.c

## Purpose
This file implements the Google Chameleon v3 I2S ASoC component and CPU DAI with custom PCM ring-buffer callbacks. It supports S32_LE playback and capture over memory-mapped TX/RX ring buffers.

## Important APIs/Data Structures
`struct chv3_i2s_dev` stores device pointers, two MMIO regions, active playback/capture substreams, and TX IRQ fetch granularity. `chv3_i2s_dai` describes continuous 8 kHz to 96 kHz, 1 to 128 channel capture/playback. `chv3_i2s_comp` provides PCM callbacks: open, close, pcm_new, hw_params, prepare, pointer, and ack.

## Control Flow
Probe maps the I2S and IRQ register regions, reads TX fetch sizing, requests the interrupt, and registers the component plus one DAI. PCM open installs hardware constraints and records the substream. `pcm_new` allocates fixed DMA buffers. `prepare` resets the selected direction, programs base address, buffer size, interrupt cadence, and enables the engine. IRQs call `snd_pcm_period_elapsed()`, and `.ack` writes ALSA application pointers back to hardware producer or consumer indices.

## Dependencies
The driver depends on platform resources, an IRQ, MMIO register access, ALSA PCM buffer allocation, ASoC component registration, and the device tree compatible `google,chv3-i2s`.

## Integration Points
Machine drivers bind to the DAI named `chv3-i2s`. The component does not use dmaengine; it owns PCM buffer allocation and hardware pointer management directly.

## Risks
The ring buffer cannot be completely full, so playback reports the hardware pointer one frame behind actual hardware position. Pointer math depends on power-of-two buffer size constraints. The ISR assumes recorded substream pointers are valid when IRQ bits are set.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_CHV3_I2S`. Runtime tests should verify IRQ delivery, period elapsed callbacks, power-of-two buffer constraints, playback underflow behavior, and capture/playback pointer progression.
