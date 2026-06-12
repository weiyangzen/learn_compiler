# Research: sources/linux/sound/soc/samsung/pcm.h

## Purpose
This header defines public clock source and divider IDs for Samsung PCM controller machine drivers.

## Important APIs/data structures
Macros are `S3C_PCM_CLKSRC_PCLK`, `S3C_PCM_CLKSRC_MUX`, and `S3C_PCM_SCLK_PER_FS`. They are passed to the DAI callbacks implemented in `pcm.c`.

## Control flow
The header has no runtime flow. Machine drivers use these constants in `snd_soc_dai_set_sysclk` and `snd_soc_dai_set_clkdiv`; `pcm.c` switches on them to select clocks and frame-sync ratio.

## Dependencies
No external headers are included. The values must match the switch cases in `s3c_pcm_set_sysclk` and `s3c_pcm_set_clkdiv`.

## Integration points
`smdk_wm8994pcm.c` includes this header to select the mux clock source and set `S3C_PCM_SCLK_PER_FS`.

## Risks
There is no type safety between sysclk IDs and divider IDs. Incorrect constants passed through ASoC APIs can produce `-EINVAL` at runtime or misclock the PCM controller if values are reused accidentally.

## Test/build signals
Build signals are successful compilation of PCM machine drivers. Runtime validation is successful 8 kHz PCM setup in `smdk_wm8994pcm.c` and correct BCLK/frame-sync generation by `pcm.c`.
