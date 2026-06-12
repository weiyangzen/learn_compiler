# Research: sources/linux/sound/soc/qcom/common.h

## Purpose
This header declares shared Qualcomm ASoC machine helper APIs and the LPASS port upper bound.

## Important APIs/data structures
`LPASS_MAX_PORT` is defined as `SENARY_MI2S_TX + 1` using Q6AFE DT binding IDs. Prototypes are provided for `qcom_snd_parse_of()`, `qcom_snd_wcd_jack_setup()`, and `qcom_snd_dp_jack_setup()`.

## Control flow
The header has no executable flow. It defines the API contract used by Qualcomm machine drivers.

## Dependencies
It includes `<dt-bindings/sound/qcom,q6afe.h>` and `<sound/soc.h>` for port IDs and ASoC types.

## Integration points
Machine drivers such as APQ8016 SBC and APQ8096 include this header for DT parsing and jack setup.

## Risks
`LPASS_MAX_PORT` is tied to a binding constant; adding higher DAI IDs requires revisiting this limit or parser validation will reject links.

## Test/build signals
Compile-time validation is successful inclusion by machine drivers and symbol resolution against `common.c`.
