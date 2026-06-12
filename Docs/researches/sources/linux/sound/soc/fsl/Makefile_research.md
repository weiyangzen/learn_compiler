# Research: sources/linux/sound/soc/fsl/Makefile

## Purpose
This Makefile maps Freescale/NXP ASoC Kconfig symbols to Kbuild object targets for CPU DAIs, DMA/PCM helpers, utility modules, and machine drivers.

## Important APIs and Data Structures
Composite objects are defined for many modules, such as `snd-soc-fsl-asrc-y`, `snd-soc-fsl-sai-y`, `snd-soc-fsl-ssi-y`, `snd-soc-fsl-utils-y`, and i.MX machine objects like `snd-soc-eukrea-tlv320-y`. `snd-soc-fsl-ssi-$(CONFIG_DEBUG_FS)` conditionally adds `fsl_ssi_dbg.o`.

`obj-$(CONFIG_...)` lines connect Kconfig symbols to the composite object targets or single source files for MPC5200 platform and board support.

## Control Flow
Kbuild evaluates the selected `CONFIG_` values and builds only the matching targets. Common CPU-interface and utility drivers are listed first, followed by MPC5200 platform/machine support, i.MX AUDMUX/PCM support, and i.MX machine support.

## Dependencies
The Makefile depends on symbols defined in the adjacent Kconfig file. It references many source files in the same directory, including the two board files in this work item: `efika-audio-fabric.o` and `eukrea-tlv320.o`.

## Integration Points
`CONFIG_SND_MPC52xx_SOC_EFIKA` builds `efika-audio-fabric.o`. `CONFIG_SND_SOC_EUKREA_TLV320` builds `snd-soc-eukrea-tlv320.o` from `eukrea-tlv320.o`. Other entries connect common symbols to CPU DAI, PCM, DMA, and utility implementations selected by machine drivers.

## Risks
Because several targets are composite modules, source/object naming must stay aligned with Kconfig and module aliases. Conditional debugfs inclusion for SSI changes object contents. Missing Kconfig selects can surface as unresolved symbols when a machine object expects a CPU DAI, codec, or PCM implementation.

## Test and Build Signals
Build tests should verify each referenced `CONFIG_` symbol generates the expected object. For this group, enabling `SND_MPC52xx_SOC_EFIKA` should build `efika-audio-fabric.o`, and enabling `SND_SOC_EUKREA_TLV320` should build `snd-soc-eukrea-tlv320.o`.
