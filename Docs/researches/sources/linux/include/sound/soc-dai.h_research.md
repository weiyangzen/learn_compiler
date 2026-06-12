# Research: sources/linux/include/sound/soc-dai.h

## Purpose
This header defines the ASoC Digital Audio Interface API. It describes physical DAI formats, clocking, TDM slot behavior, DAI driver callbacks, DAI runtime state, and PCM/compressed operation dispatch for CPU and codec DAIs.

## Important APIs and Data Structures
Format macros describe I2S, left/right-justified, DSP A/B, AC97, PDM, clock gating, polarity, clock provider/consumer roles, and possible-format bitmaps. TDM idle constants describe slot behavior when inactive. Public APIs configure sysclk, clock dividers, PLLs, BCLK ratio, format, TDM slots, TDM idle modes, channel maps, tristate, mute, stream objects, and DAI PCM/compress lifecycle. `struct snd_soc_dai_ops` is the PCM/control callback table; `struct snd_soc_cdai_ops` is the compressed-audio callback table. `struct snd_soc_dai_driver` describes capabilities and symmetry requirements. `struct snd_soc_dai_stream` tracks per-direction widget, active count, TDM mask, and DMA data. `struct snd_soc_dai` is the runtime DAI object.

## Control Flow
Machine and core code configure DAIs before or during `hw_params`, setting clocks, formats, TDM masks, and channel maps. PCM lifecycle dispatch calls startup, hw_params, prepare, trigger, hw_free, and shutdown across participating DAIs. Compressed streams use the compressed DAI operation set. Stream activation helpers update per-direction active counts, and inline accessors attach DAPM widgets, DMA data, TDM masks, driver data, and opaque stream handles.

## Dependencies
The header depends on Linux lists, ASoC UAPI format constants, PCM/compress stream types, DAPM widgets, AC97 ops, and the ASoC runtime/card/component structures declared elsewhere.

## Integration Points
DAIs are the endpoints connected by `snd_soc_dai_link` in `soc.h`. They integrate with DAPM through stream widgets, with DMA engines through per-stream DMA data, with SoundWire or other bus-specific streams through `set_stream()`/`get_stream()`, and with machine drivers through DAI format and TDM configuration.

## Risks
DAI format bitfields must be composed with the correct masks; provider/consumer naming is codec-relative in some macros. Trigger callbacks can receive repeated or unexpected command sequences, so drivers must not assume strict START/STOP pairing. The inline `set_stream()` and `get_stream()` helpers dereference `dai->driver->ops`, so DAIs using them need valid ops tables.

## Test and Build Signals
Build signals include CPU/codec DAI drivers compiling across PCM, compressed, AC97, SoundWire, and topology users. Runtime signals include successful format negotiation, matching clock/TDM settings on both ends of a link, correct active counts for playback/capture, valid mute behavior, and clean rollback of DAI startup/hw_params/trigger paths.
