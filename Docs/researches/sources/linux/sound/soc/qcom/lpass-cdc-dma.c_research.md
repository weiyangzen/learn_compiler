# Research: sources/linux/sound/soc/qcom/lpass-cdc-dma.c

## Purpose
This file implements DAI operations for Qualcomm LPASS codec DMA ports. It configures codec DMA interface selection, channel count, packing, frame-sync timing, memory clocks, and enable/disable sequencing for RXTX and VA CDC DMA paths.

## Important APIs/data structures
`enum codec_dma_interfaces` maps CDC DMA DAI IDs to hardware interface numbers. `__lpass_get_dmactl_handle()` selects the correct `struct lpaif_dmactl` array and channel index from the DAI ID and PCM private DMA channel. The exported `asoc_qcom_lpass_cdc_dma_dai_ops` provides startup, shutdown, hw_params, and trigger callbacks.

## Control flow
Startup sets the relevant codec or VA memory clock to 153.6 MHz and enables it based on DAI ID range. `hw_params` maps 1/2/4/6/8 PCM channels into codec channel field values. On trigger start/resume/release, `__lpass_platform_codec_intf_init()` writes codec interface, frame-sync, pack, and enable fields. On stop/suspend/pause, trigger writes codec enable off.

## Dependencies
Dependencies include LPASS DT binding IDs, clock APIs, ASoC DAI/PCM runtime APIs, regmap fields, and `lpass.h`/`lpass-lpaif-reg.h` structures.

## Integration points
SoC variant DAI definitions assign these ops to CDC DMA DAIs, while `lpass-cpu.c` initializes the RXTX/VA regmaps, regmap fields, memory clocks, and LPM buffer addresses when codec DMA ports are present.

## Risks
The VA startup/shutdown switch ranges use `LPASS_CDC_DMA_VA_TX0 ... LPASS_CDC_DMA_VA_TX0`, covering only VA_TX0 in this source snapshot. `__lpass_platform_codec_intf_init()` return value is ignored by the trigger start path. Invalid DAI IDs log errors but some paths continue returning success.

## Test/build signals
Build requires `SND_SOC_LPASS_CDC_DMA` and shared LPASS headers. Runtime tests should cover RX, TX, and VA CDC DMA IDs, all supported channel counts, memory clock enable/disable, DMA channel index offsets, and codec enable field transitions.
