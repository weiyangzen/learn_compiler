# Research: sources/linux/sound/soc/qcom/lpass-lpaif-reg.h

## Purpose

This header defines LPASS Low Power Audio Interface register-address and bit-value macros for I2S control, IRQ handling, standard RDMA/WRDMA, HDMI RDMA, and codec DMA register spaces. It is the shared address arithmetic layer used by SoC variant tables and the LPASS platform PCM driver.

## Important APIs/data structures

- `LPAIF_I2SCTL_REG_ADDR()` and `LPAIF_I2SCTL_REG()` compute I2S control addresses from variant base, stride, and port.
- I2S constants define loopback, speaker/mic enable, SD-line mode selections, mono/stereo, word-select source, bit width, and reset-state values.
- `LPAIF_IRQ*_REG()` macros cover legacy host IRQ registers; `LPAIF_RXTX_IRQ*_REG()` and `LPAIF_VA_IRQ*_REG()` cover codec DMA IRQ banks; `LPASS_HDMITX_APP_IRQ*_REG()` covers HDMI/DP IRQs.
- `LPAIF_IRQ_PER()`, `LPAIF_IRQ_XRUN()`, `LPAIF_IRQ_ERR()`, and `LPAIF_IRQ_ALL()` encode three interrupt bits per DMA channel; HDMI-specific bits add preload, metadata done, and audio-disable events.
- `LPAIF_RDMA*`, `LPAIF_WRDMA*`, and `LPAIF_HDMI_RDMA*` macros produce DMA control/base/buffer/current/period register addresses.
- `LPAIF_CDC_*` and `__LPAIF_CDC_DMA_REG()` select RXTX or VA codec DMA address spaces based on DAI id helpers.
- `LPAIF_DMACTL_*` constants encode burst, WPS count, FIFO watermark, enable, and dynamic clock values.

## Control flow

There is no executable code, but several macros implement selection logic. `LPAIF_DMACTL_REG()` and related macros first test `is_cdc_dma_port(dai_id)`, then select codec or conventional DMA register paths. Conventional playback routes to RDMA or HDMI RDMA for `LPASS_DP_RX`; capture routes to WRDMA. Codec DMA paths choose RXTX or VA through `is_rxtx_cdc_dma_port(dai_id)` and direction.

## Dependencies

The macros assume a visible `struct lpass_variant *v`, ALSA stream direction constants such as `SNDRV_PCM_STREAM_PLAYBACK`, and helper functions `is_cdc_dma_port()` and `is_rxtx_cdc_dma_port()` from `lpass.h`. Because it is included by LPASS C files after common LPASS definitions, the dependency is macro-level rather than explicit.

## Integration points

`lpass-platform.c` uses these macros for DMA reset, buffer programming, pointer reads, IRQ clearing/enabling, and codec/HDMI register selection. SoC variant files provide the base/stride members consumed by address macros and regmap field descriptors that match the bit-value constants here. `lpass.h` defines the DAI id helpers that let these macros dispatch to MI2S, DP, RXTX codec DMA, or VA codec DMA register banks.

## Risks

Macro dispatch hides substantial register-selection logic, so incorrect DAI id ranges or channel start values can compute valid-looking but wrong addresses. WRDMA macros subtract `wrdma_channel_start`, `rxtx_wrdma_channel_start`, or `va_wrdma_channel_start`; using an unadjusted channel outside the expected range risks underflowed offsets. HDMI/DP playback is selected by `dai_id == LPASS_DP_RX`, so any new DP-like DAI id must update these macros or route incorrectly.

## Test/build signals

Compile failures will surface if variant members, DAI id helpers, or ALSA direction constants are not visible at macro expansion sites. Runtime validation comes from DMA register programming during PCM open/prepare/trigger, correct period interrupts, and absence of bus-access, underrun, or stuck IRQ behavior in LPASS playback/capture paths.
