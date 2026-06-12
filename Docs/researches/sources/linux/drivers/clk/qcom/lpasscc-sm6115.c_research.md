# Research: sources/linux/drivers/clk/qcom/lpasscc-sm6115.c

## Purpose
Provides reset-only registration for SM6115 LPASS audio CC and LPASS CC blocks. It is a minimal Qualcomm common-clock-controller wrapper with no clock or GDSC definitions.

## Important APIs/data structures
- `lpass_audiocc_sm6115_resets[]` exports `LPASS_AUDIO_SWR_RX_CGCR`.
- `lpasscc_sm6115_resets[]` exports `LPASS_SWR_TX_CONFIG_CGCR`.
- Two `regmap_config` objects label the register windows as `"lpass-audio-csr"` and `"lpass-tcsr"`.
- `lpass_audiocc_sm6115_reset_desc` and `lpasscc_sm6115_reset_desc` are selected through OF match data.

## Control flow
`lpasscc_sm6115_probe()` fetches the descriptor using `of_device_get_match_data()` and calls `qcom_cc_probe_by_index(pdev, 0, desc)`. The OF table maps the two compatibles directly to the corresponding reset descriptor.

## Dependencies
- Qualcomm common reset-controller support via `qcom_cc_probe_by_index()`.
- DT binding reset IDs from `qcom,sm6115-lpasscc.h`.
- A single MMIO resource at index 0.

## Integration points
- Exposes either the LPASS audio CC reset provider or the LPASS CC reset provider depending on compatible.
- Uses a small 0x1000-byte register window and no additional power-management logic.

## Risks
- Minimal code means correctness is almost entirely determined by the reset register offsets and bit indices.
- Because the driver exposes only resets, any consumer expecting clocks from the same node would be mismatched by design.

## Test/build signals
- Build success is a low bar and mainly checks the SM6115 binding header and common-helper APIs.
- Runtime validation is successful `qcom_cc_probe_by_index()` registration for both compatibles.
- Functional testing should verify that reset pulses propagate to the corresponding SoundWire blocks.
