# Research: sources/linux/sound/soc/qcom/lpass-apq8016.c

## Purpose
This file provides APQ8016-specific LPASS CPU DAI variant data and platform driver registration. It defines MI2S DAI capabilities, DMA channel allocation policy, clock initialization, and register-field layout for the shared LPASS CPU/platform code.

## Important APIs/data structures
`apq8016_lpass_cpu_dai_driver[]` defines Primary, Secondary, Tertiary, and Quaternary MI2S DAIs with playback/capture directions and 8-96 kHz S16/S24/S32 capabilities. `apq8016_data` is the central `struct lpass_variant`, containing register bases/strides, channel counts, reg fields, clock names, DAI arrays, and callbacks. DMA channel helpers allocate playback from RDMA channels and capture from WRDMA channel range.

## Control flow
The shared platform probe matches this variant, then calls `apq8016_lpass_init()`. Init allocates bulk clocks from variant names, enables them, obtains `ahbix-clk`, sets it to `LPASS_AHBIX_CLOCK_FREQUENCY`, and enables it. Exit disables bulk clocks and AHBIX. The platform driver delegates probe/remove to shared LPASS CPU functions.

## Dependencies
Dependencies include common clock, ASoC DAI APIs, APQ8016 LPASS DT bindings, `lpass-lpaif-reg.h`, and `lpass.h`.

## Integration points
OF compatibles are `qcom,lpass-cpu-apq8016` and `qcom,apq8016-lpass-cpu`. The variant references exported ops `asoc_qcom_lpass_cpu_dai_ops` and shared platform functions from `lpass-cpu.c`.

## Risks
The file mutates shared variant DAI structures indirectly through the common probe when SD-line modes constrain channels. The Quaternary name is misspelled as `Quatenary` in DAI names, which may be ABI-visible. DMA allocation uses one bitmap for both directions and relies on correct channel ranges.

## Test/build signals
Build requires `SND_SOC_LPASS_APQ8016`, LPASS CPU, and LPASS platform support. Runtime validation should cover clock acquisition/enabling, DMA channel exhaustion/freeing, all MI2S DAIs, deprecated compatible warning, and clean exit on remove.
