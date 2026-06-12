# Research: sources/linux/sound/soc/intel/avs/pcm.h

## Purpose
`pcm.h` is a minimal public header for the AVS PCM layer. It exposes the period-elapsed callback helper used outside `pcm.c` while hiding the large PCM implementation details.

## Important APIs/data structures
- Declares `void avs_period_elapsed(struct snd_pcm_substream *substream);`.
- Includes `<sound/pcm.h>` for `struct snd_pcm_substream`.
- Uses a normal include guard for the AVS PCM header.

## Control flow
- The header has no executable flow.
- Callers pass a PCM substream to `avs_period_elapsed()`, whose implementation schedules work to call `snd_pcm_period_elapsed()` from process context.

## Dependencies
- Depends only on ALSA PCM type definitions.
- The implementation in `pcm.c` depends on ASoC runtime data and `struct avs_dma_data` stored on the CPU DAI.

## Integration points
- Intended for low-level stream/interrupt code that needs to report elapsed PCM periods without depending on all of `pcm.c`.
- Bridges HDA/DSP interrupt-side period reporting into the ALSA PCM core through the AVS component state.

## Risks
- The function assumes startup has already associated valid AVS DMA data with the DAI/substream.
- Calling it after shutdown or before startup would schedule work on invalid or missing per-stream state.

## Test/build signals
- Compile coverage checks that external users see the prototype and correct ALSA type.
- Runtime signal is successful PCM period wake/progress without direct interrupt-context calls into ALSA period handling.
