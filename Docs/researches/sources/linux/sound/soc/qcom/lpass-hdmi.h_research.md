# Research: sources/linux/sound/soc/qcom/lpass-hdmi.h

## Purpose

This header defines the LPASS HDMI/DisplayPort transmit control surface used by Qualcomm ASoC LPASS drivers. It centralizes symbolic values, register-address helper macros, and small regmap-field container structures for HDMI TX reset, legacy mode, VBIT, parity, stream, metadata, and HDMI DMA controls. The file is declarative: it does not execute hardware operations itself, but it shapes how SoC variant tables and LPASS platform/CPU DAI code address HDMI registers.

## Important APIs/data structures

- `LPASS_HDMITX_*`, `LPASS_DP_AUDIO_*`, `LPASS_SAMPLING_FREQ*`, `LPASS_DATA_FORMAT_*`, and related masks encode HDMI TX metadata and stream settings.
- `LPASS_HDMI_TX_*_ADDR(v)` macros derive register addresses from a `struct lpass_variant`.
- `LPASS_HDMI_TX_CH_LSB_ADDR(v, port)`, `LPASS_HDMI_TX_CH_MSB_ADDR(v, port)`, and `LPASS_HDMI_TX_DMA_ADDR(v, port)` apply per-channel/per-DMA strides.
- `struct lpass_sstream_ctl` groups regmap fields for stream enable, DMA selection, layout, DP audio, and packet/stuffing control.
- `struct lpass_dp_metadata_ctl` groups fields for mute, channel count/type, audio infoframe byte, frequency, MST index, and DP TX index.
- `struct lpass_hdmi_tx_ctl`, `struct lpass_hdmitx_dmactl`, and `struct lpass_vbit_ctrl` group reset, DMA hardware channel/user controls, and VBIT controls.
- `asoc_qcom_lpass_hdmi_dai_ops` is declared as the HDMI DAI operation table implemented outside this file.

## Control flow

There is no runtime control flow in this header. The operational pattern is: a SoC variant defines concrete register offsets and `struct reg_field` descriptors; probe/allocation code creates `struct regmap_field` handles using those descriptors; HDMI DAI/platform paths later write the fields using the constants and structures declared here.

## Dependencies

The header depends on Linux regmap definitions via `<linux/regmap.h>` and on bit-mask helpers such as `GENMASK` being available through included kernel headers. It depends conceptually on `struct lpass_variant`, which owns the address members consumed by the macros, but avoids including `lpass.h` to keep the dependency direction from the common LPASS header toward HDMI helpers.

## Integration points

The structures are embedded in `struct lpass_data` from `lpass.h`. SC7180 and SC7280 variant tables populate matching `struct reg_field` descriptors for HDMI/DP fields. The LPASS HDMI DAI ops use `asoc_qcom_lpass_hdmi_dai_ops`, while `lpass-platform.c` uses HDMI RDMA and IRQ address macros from `lpass-lpaif-reg.h` plus this header's data model for DP playback support.

## Risks

Register offsets are carried indirectly through variant fields, so a wrong stride or base address silently redirects field access. The definitions mix HDMI and DisplayPort naming; callers must understand that `LPASS_DP_RX` routes through HDMI TX registers on these SoCs. Constants such as bit-width and sampling-frequency values are hardware encodings, not human-readable sample sizes, so reusing them outside the intended register fields can misprogram metadata.

## Test/build signals

Build coverage comes from any target enabling the Qualcomm LPASS HDMI/DP DAI code and SoC variants that include this header. Compile failures would typically appear as missing `struct reg_field`/`regmap_field` members or unresolved `asoc_qcom_lpass_hdmi_dai_ops`. Runtime signals include successful DP/HDMI PCM playback, correct channel/status metadata, and absence of HDMI IRQ or DMA setup errors in kernel logs.
