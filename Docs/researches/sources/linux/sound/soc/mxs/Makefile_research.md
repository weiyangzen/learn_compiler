# Research: sources/linux/sound/soc/mxs/Makefile

## Purpose
This Makefile maps MXS ASoC Kconfig symbols to object modules.

## Important APIs/data structures
It defines `snd-soc-mxs-y := mxs-saif.o`, `snd-soc-mxs-pcm-y := mxs-pcm.o`, and `snd-soc-mxs-sgtl5000-y := mxs-sgtl5000.o`.

## Control flow
When `CONFIG_SND_MXS_SOC` is enabled, both the SAIF CPU driver and PCM helper modules are built. When `CONFIG_SND_SOC_MXS_SGTL5000` is enabled, the machine driver is built.

## Dependencies
The Makefile depends on Kbuild variables supplied by the kernel build system and symbols from `Kconfig`.

## Integration points
Objects generated here provide the SAIF DAI, dmaengine PCM registration helper, and SGTL5000 board card consumed by MXS audio platforms.

## Risks
Splitting `mxs-pcm.o` into a separate module means symbol export/import ordering must be valid when SAIF calls `mxs_pcm_platform_register()`.

## Test/build signals
Expected build artifacts are `snd-soc-mxs.o`, `snd-soc-mxs-pcm.o`, and optionally `snd-soc-mxs-sgtl5000.o`.
