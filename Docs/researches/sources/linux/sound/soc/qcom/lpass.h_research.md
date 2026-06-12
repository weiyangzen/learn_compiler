# Research: sources/linux/sound/soc/qcom/lpass.h

## Purpose

This is the central shared header for Qualcomm LPASS ASoC CPU/platform drivers. It defines LPASS-wide constants, DAI id classification helpers, regmap-field container structures, the per-device runtime state `struct lpass_data`, the SoC description table `struct lpass_variant`, PCM private data, and exported entry points between CPU DAI and platform code.

## Important APIs/data structures

- `LPASS_*` constants define clock frequency, maximum port/channel counts, codec DMA channel masks, and power-domain counts.
- `QCOM_REGMAP_FIELD_ALLOC()` is a small allocation/error macro for single regmap fields.
- `is_cdc_dma_port()` and `is_rxtx_cdc_dma_port()` classify LPASS CDC DMA DAI ids across RX, TX, and VA ranges.
- `struct lpaif_i2sctl` stores regmap fields for I2S loopback, speaker/mic enable and mode, mono flags, word-select source, and bit width.
- `struct lpaif_dmactl` stores conventional, HDMI, and codec DMA control fields including interface, burst, WPS count, FIFO watermark, enable, dynamic clock, burst extensions, and codec interface controls.
- `struct lpass_data` is per-device runtime state: clocks, SD modes, prepared flags, MMIO/regmaps, IRQs, variant pointer, DMA bitmaps, active substreams, clock bulk, regmap-field handles, and HDMI control handles.
- `struct lpass_variant` is the SoC contract: register bases/strides/channel counts, `struct reg_field` descriptors, HDMI field descriptors, DMA channel starts, hooks, DAI driver arrays, DAI clock names, and clock list.
- Exported declarations connect shared CPU/platform probe, remove, shutdown, DAI ops, and `asoc_qcom_lpass_platform_register()`.

## Control flow

This header has inline classification helpers but no full driver flow. At runtime, SoC-specific files instantiate `struct lpass_variant`; shared probe stores it in `struct lpass_data`; CPU DAI and platform code use the variant to allocate regmap fields, configure clocks, allocate DMA channels, and register component/DAI operations.

## Dependencies

It depends on Linux clock, compiler, platform-device, and regmap APIs, Qualcomm LPASS and Q6AFE dt-bindings, `common.h`, and `lpass-hdmi.h`. It intentionally aggregates both memory-mapped LPASS and HDMI/codec DMA concepts because the shared platform driver needs all of them.

## Integration points

Every listed LPASS SoC file includes this header to populate variant data and expose DAIs. `lpass-platform.c` uses `struct lpass_data`, `struct lpass_variant`, and classification helpers intensively. HDMI structures from `lpass-hdmi.h` are embedded in `struct lpass_data`. QDSP6-facing ids enter through dt-bindings but this header is primarily for the memory-mapped LPASS driver family.

## Risks

`struct lpass_variant` is large and positional in meaning: missing or mismatched fields can break runtime register programming without compile-time warnings. DMA channel maximum constants must remain compatible with SoC channel counts or active-substream arrays can be indexed incorrectly. DAI id range helpers are central to register selection; adding new CDC DMA ids requires updating these helpers and platform switches together.

## Test/build signals

Build signals include all LPASS SoC drivers compiling against the same variant structure and exported DAI/platform symbols. Runtime signals include successful probe allocation of `struct lpass_data`, correct regmap setup for enabled maps, proper DMA bitmap behavior, and clean use of CPU, HDMI, and CDC DMA DAI ops.
