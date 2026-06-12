# Research: sources/linux/sound/soc/qcom/Makefile

## Purpose
This Makefile maps Qualcomm ASoC Kconfig symbols to Kbuild object modules and the QDSP6 subdirectory.

## Important APIs/data structures
It defines platform object groups for LPASS CPU, platform, HDMI, CDC DMA, and SoC variants, plus machine objects for Storm, APQ8016 SBC, APQ8096, SC7180/SC7280/SC8280XP, SDM845, SM8250, X1E80100, common helpers, SoundWire helpers, and USB offload utilities.

## Control flow
Kbuild includes each `snd-soc-*` object based on matching `CONFIG_` symbols. The `qdsp6/` directory is included when `CONFIG_SND_SOC_QDSP6` is enabled.

## Dependencies
The Makefile depends on the adjacent Qualcomm Kconfig symbols and common kernel Kbuild behavior.

## Integration points
Objects built here provide shared exported symbols consumed across LPASS platform drivers and machine drivers, especially `snd-soc-qcom-common`, `snd-soc-lpass-cpu`, and `snd-soc-lpass-platform`.

## Risks
The LPASS platform is split across multiple modules; missing one selected helper can produce unresolved symbols. Offload utilities use `-objs` naming while most others use `-y`, so symbol naming should be checked when extending the file.

## Test/build signals
Expected artifacts include `snd-soc-lpass-cpu`, `snd-soc-lpass-cdc-dma`, `snd-soc-lpass-hdmi`, machine modules, `snd-soc-qcom-common`, and qdsp6 objects under their config combinations.
