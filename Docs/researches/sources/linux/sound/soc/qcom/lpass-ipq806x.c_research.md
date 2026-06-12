# Research: sources/linux/sound/soc/qcom/lpass-ipq806x.c

## Purpose

This file provides the IPQ806x-specific LPASS CPU DAI platform driver. It supplies one MI2S playback DAI, describes the IPQ806x LPAIF register layout through `struct lpass_variant`, and plugs platform-specific clock and DMA-channel hooks into the shared LPASS CPU/platform driver framework.

## Important APIs/data structures

- `ipq806x_lpass_cpu_dai_driver` exposes a single DAI with id `IPQ806X_LPAIF_I2S_PORT_MI2S`, playback-only PCM capabilities from 8 kHz to 96 kHz, 1 to 8 channels, and S16/S24/S32 formats.
- `enum lpaif_i2s_ports` names the SoC's LPASS I2S port indexes.
- `enum lpaif_dma_channels` names RDMA channel choices; only `IPQ806X_LPAIF_RDMA_CHAN_MI2S` is allocated here.
- `ipq806x_lpass_init()` obtains `ahbix-clk`, sets it to `LPASS_AHBIX_CLOCK_FREQUENCY`, and enables it.
- `ipq806x_lpass_exit()` disables that clock.
- `ipq806x_lpass_alloc_dma_channel()` returns the fixed MI2S playback RDMA channel and rejects capture with `-EINVAL`.
- `ipq806x_data` is the key variant table: register bases/strides, regmap field layouts for I2S/RDMA/WRDMA, DAI clock names, and hook pointers.
- `ipq806x_lpass_cpu_platform_driver` binds the compatible string `qcom,lpass-cpu` to the shared LPASS probe/remove functions.

## Control flow

Device-tree matching selects `ipq806x_data` and `asoc_qcom_lpass_cpu_platform_probe()` initializes the shared LPASS device using it. During probe, the variant's `init` hook enables the AHBIX clock. PCM open later calls the variant `alloc_dma_channel` hook from `lpass-platform.c`; playback always receives the fixed MI2S RDMA channel. Remove calls the shared remove path, which eventually invokes `ipq806x_lpass_exit()` to disable the clock.

## Dependencies

The file depends on Linux clock, device tree, platform driver, and ASoC DAI/PCM APIs. It includes `lpass-lpaif-reg.h` for LPAIF encodings and `lpass.h` for shared LPASS types, constants, and exported probe/remove/DAI ops.

## Integration points

`ipq806x_data` integrates with `lpass-platform.c` through DMA register field descriptors and the allocation hooks. It integrates with LPASS CPU DAI code through `asoc_qcom_lpass_cpu_dai_ops`, DAI clock-name arrays, and shared probe/remove callbacks. The fixed compatible string is generic (`qcom,lpass-cpu`), so this driver expects platform/device-tree selection consistent with the IPQ806x register map.

## Risks

Capture is explicitly not implemented despite WRDMA fields being present in the variant table. DMA allocation is static and does not inspect existing users, so concurrent playback assumptions must be enforced higher up. Clock setup returns from a shared error label even on early failures; this is simple but makes future multi-clock cleanup easy to get wrong. The generic compatible string risks binding ambiguity if other LPASS CPU drivers use similar names.

## Test/build signals

Build coverage requires `lpass.h` declarations and the shared LPASS CPU/platform objects to be available. Runtime signals include successful probe with `ahbix-clk`, debug logging of the configured rate, successful MI2S playback open, and no `error setting rate`, `error enabling ahbix_clk`, or DMA channel `-EINVAL` failures for playback. Capture attempts should fail because the allocation hook rejects non-playback streams.
