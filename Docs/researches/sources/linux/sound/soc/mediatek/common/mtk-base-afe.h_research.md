# Research: sources/linux/sound/soc/mediatek/common/mtk-base-afe.h

## Purpose

This header defines the common MediaTek AFE model: register metadata, IRQ metadata, platform callbacks, memif state, DAI grouping, and audio SMC operation IDs.

## Important APIs and Data Structures

- `enum mtk_audio_smc_call_op` lists secure monitor audio operations for DRAM, SRAM, ADSP, domain sidebands, and BTCVSD controls.
- `struct mtk_base_memif_data` describes per-memory-interface register offsets, shifts, masks, channel/rate/format fields, and playback buffer controls.
- `struct mtk_base_irq_data` describes IRQ counter, sample-rate, enable, clear, and status fields.
- `struct mtk_base_afe` is the central SoC AFE state and callback container.
- `struct mtk_base_afe_memif`, `mtk_base_afe_irq`, and `mtk_base_afe_dai` hold runtime memif, IRQ, and sub-DAI data.

## Control Flow

The header has no execution, but the data it defines drives common FE, platform, suspend/resume, and SoC-specific register programming paths.

## Dependencies

It depends on MediaTek SIP service definitions and ASoC/PCM types provided by consumers.

## Integration Points

All MediaTek common AFE helpers use these structures as their contract with SoC-specific drivers, allowing shared code to program registers through data tables.

## Risks

Many fields use negative or zero values as optional/no-op markers, so SoC data tables must be precise. Misconfigured shifts or masks can affect unrelated hardware bits. Callback pointers must be initialized before common helpers call them.

## Test and Build Signals

Build signals include successful compilation of common and SoC-specific AFE drivers. Runtime signals are correct memif programming, IRQ allocation, and suspend/resume register restoration through these metadata tables.
