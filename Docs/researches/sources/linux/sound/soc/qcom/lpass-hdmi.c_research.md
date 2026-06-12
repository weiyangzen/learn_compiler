# Research: sources/linux/sound/soc/qcom/lpass-hdmi.c

## Purpose
This file implements Qualcomm LPASS HDMI/DisplayPort audio DAI operations. It programs HDMI TX channel-status bits, metadata, stream controls, parity/vbit behavior, mute state, and stream enable/disable around PCM hw_params, prepare, and trigger events.

## Important APIs/data structures
The exported `asoc_qcom_lpass_hdmi_dai_ops` contains `hw_params`, `prepare`, and `trigger`. It operates on HDMI-related regmap fields stored in `struct lpass_data`: `tx_ctl`, `hdmitx_legacy_en`, `hdmitx_parity_calc_en`, `vbit_ctl`, `hdmitx_ch_msb/lsb`, `hdmi_tx_dmactl`, `meta_ctl`, and `sstream_ctl`.

## Control flow
`hw_params` validates 16- or 24-bit audio and 32/44.1/48 kHz rates, constructs channel-status fields, resets TX, disables legacy mode, enables parity calculation, configures VBIT replacement, writes channel status, selects software channel/user data through DMA control fields, mutes, writes DP audio metadata, disables the stream, and configures stream-control defaults. Prepare enables the stream and unmutes. Trigger start/resume/release enables stream and unmutes; stop/suspend/pause disables stream, mutes, and clears DP audio.

## Dependencies
Dependencies include ASoC PCM params/DAI APIs, regmap fields, SC7180 LPASS DT binding constants, and LPASS structures from `lpass.h`/`lpass-lpaif-reg.h`.

## Integration points
`lpass-cpu.c` initializes the HDMI regmap and bitfields when a child DAI with `LPASS_DP_RX` is parsed. SoC variant DAI definitions attach these ops to the HDMI/DP RX DAI.

## Risks
Rate support is limited to 32, 44.1, and 48 kHz, and bit width support is limited to 16/24. The error message for invalid rate mentions bit width, which can mislead debugging. The implementation programs only channel/status DMA index `0`, so multi-DMA HDMI use would require extension.

## Test/build signals
Build requires `SND_SOC_LPASS_HDMI` and LPASS HDMI-capable variant data. Runtime validation should exercise hw_params for valid/invalid formats and rates, prepare/start/stop mute transitions, DP metadata correctness, and HDMI bitfield initialization from the CPU platform probe.
