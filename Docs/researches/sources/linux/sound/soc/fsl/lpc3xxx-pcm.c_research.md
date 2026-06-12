# Research: sources/linux/sound/soc/fsl/lpc3xxx-pcm.c

## Purpose
`lpc3xxx-pcm.c` registers the DMAengine PCM component for LPC32xx/LPC3xxx I2S. It supplies PCM hardware constraints, PL08x DMA filtering, and an ASoC component wrapper.

## Important APIs/Data Structures
- `STUB_FORMATS` lists broad PCM formats accepted at the PCM layer.
- `lpc3xxx_pcm_hardware` defines mmap/interleaved/block-transfer capabilities and buffer/period limits.
- `lpc3xxx_dmaengine_pcm_config` references the hardware limits, `snd_dmaengine_pcm_prepare_slave_config`, `pl08x_filter_id`, and a 128 KiB preallocation size.
- Exported `lpc3xxx_pcm_register()` registers DMAengine PCM and a component named `"lpc32xx-pcm"`.

## Control Flow
The I2S probe calls `lpc3xxx_pcm_register()`. The function first registers DMAengine PCM with the static config and, if successful, registers the simple ASoC component. Errors are logged and returned.

## Dependencies
- Depends on PL08x DMA filter support, DMAengine PCM helpers, ASoC core, and `lpc3xxx-i2s.h`.
- The I2S DAI must initialize per-direction DMA addresses and maxburst before streams are used.

## Integration Points
- Companion to `lpc3xxx-i2s.c`; it supplies the PCM platform side for the CPU DAI.
- Allows machine drivers to use standard DMAengine PCM operations.

## Risks
- PCM format list is broader than the I2S DAI formats, so final constraints rely on DAI negotiation.
- No custom open/trigger/pointer callbacks exist here; correctness depends on DMAengine PCM defaults and DMA controller capabilities.

## Test/Build Signals
- Build requires PL08x and DMAengine PCM support.
- Runtime signals include DMA channel allocation, preallocated buffers, and successful playback/capture through LPC32xx I2S.
