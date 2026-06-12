# Research: sources/linux/sound/soc/qcom/qdsp6/Makefile

## Purpose

This Makefile defines how the Qualcomm QDSP6 ASoC driver objects are grouped and built under Kconfig control. It maps feature configuration symbols to object files, combines common multi-object modules, and establishes which source files participate in QDSP6 audio frontend, ADM, ASM, APM/AudioReach, PRM, and USB support.

## Important APIs/data structures

- `snd-q6dsp-common-y` groups `q6dsp-common.o`, `q6dsp-lpass-ports.o`, and `q6dsp-lpass-clocks.o` into a shared common module.
- `snd-q6apm-y` groups `q6apm.o`, `audioreach.o`, and `topology.o` into the APM/AudioReach module.
- `obj-$(CONFIG_SND_SOC_QDSP6_COMMON)` through `obj-$(CONFIG_SND_SOC_QDSP6_USB)` map Kconfig symbols to built objects.
- Relevant listed files are included through `CONFIG_SND_SOC_QDSP6_AFE_DAI` (`q6afe-dai.o`), `CONFIG_SND_SOC_QDSP6_AFE_CLOCKS` (`q6afe-clocks.o`), `CONFIG_SND_SOC_QDSP6_ADM` (`q6adm.o`), and `CONFIG_SND_SOC_QDSP6_APM` (`snd-q6apm.o`, including `audioreach.o`).

## Control flow

There is no runtime control flow. Build-time control flow is Kbuild expansion: enabled config symbols add object files to the build, and composite `*-y` variables cause multiple objects to be linked into one module or built-in object.

## Dependencies

This file depends on Linux Kbuild conventions and Kconfig symbols defined elsewhere in the kernel tree. The object groupings imply source-level dependencies: `audioreach.o` is linked with `q6apm.o` and `topology.o`, while many DAI/clock/routing drivers depend on common QDSP6 helpers.

## Integration points

The Makefile is the integration gate between Kconfig selection and compiled driver availability. ASoC machine drivers and device-tree compatibles only bind at runtime if the corresponding object is built. For this subset, it determines whether q6adm, q6afe-clocks, q6afe-dai, and AudioReach support are present.

## Risks

Incorrect Kconfig selection can produce unresolved symbols if a driver using common helpers is built without the helper module. Moving a source file between composite modules changes symbol visibility and module load ordering. AudioReach support depends on `snd-q6apm-y`; enabling APM-related DAI code without the APM core would break integration.

## Test/build signals

Build signals are direct: enabling each `CONFIG_SND_SOC_QDSP6_*` symbol should produce the expected object or module. Linker errors around q6apm/audioreach, q6afe, or q6dsp common helpers indicate a Makefile/Kconfig dependency problem. Runtime signals include module loading and device-tree compatible matching for q6afe-dai, q6afe-clocks, q6adm, APM, PRM, and USB components.
