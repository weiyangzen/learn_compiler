# Research: sources/linux/sound/soc/qcom/Kconfig

## Purpose
This Kconfig file defines the Qualcomm ASoC menu, LPASS platform building blocks, QDSP6 DSP support, machine drivers, SoundWire helpers, and USB offload utility selections.

## Important APIs/data structures
Key symbols include `SND_SOC_QCOM`, `SND_SOC_LPASS_CPU`, `SND_SOC_LPASS_PLATFORM`, `SND_SOC_LPASS_HDMI`, `SND_SOC_LPASS_CDC_DMA`, LPASS SoC variants, QDSP6 component symbols, and machine-driver symbols such as `SND_SOC_APQ8016_SBC`, `SND_SOC_MSM8996`, `SND_SOC_SC7180`, `SND_SOC_SC7280`, `SND_SOC_SM8250`, `SND_SOC_SC8280XP`, and `SND_SOC_X1E80100`.

## Control flow
Enabling the Qualcomm menu exposes low-level LPASS blocks and higher-level machine drivers. Machine symbols select the LPASS/QDSP6/common helper stacks they need.

## Dependencies
Top-level depends on `ARCH_QCOM || COMPILE_TEST`. Individual machine drivers depend on combinations of QCOM APR, COMMON_CLK, I2C, SOUNDWIRE, GPIOLIB, SND_SOC_USB, and codec dependencies.

## Integration points
The symbols feed `sources/linux/sound/soc/qcom/Makefile`, selecting the exact platform, machine, common, SoundWire, offload, and qdsp6 subdirectory builds.

## Risks
Dependency chains are broad and easy to misconfigure, especially QDSP6/SoundWire/codec combinations. Some symbols are tristate helpers without prompts and are expected to be selected by visible machine options.

## Test/build signals
Build validation should cover LPASS-only APQ8016, QDSP6-based MSM8996/APQ8096, SoundWire platforms, and the qdsp6 subdirectory inclusion when `SND_SOC_QDSP6` is enabled.
