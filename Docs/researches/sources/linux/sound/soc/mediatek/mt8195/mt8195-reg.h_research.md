# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-reg.h

## Purpose

This header is the MT8195 audio front end register map. It gives the driver code symbolic names for SRAM layout, top audio control registers, interrupt registers, audio routing matrices, memory-interface windows, digital interfaces, ADDA/DMIC/MTKAIF blocks, ASRC blocks, secure audio masks, and bitfield helpers. It contains no executable logic; its purpose is to make register access in MT8195 ASoC driver code readable and mechanically consistent.

## Important APIs/Data Structures

- `AFE_SRAM_BASE` and `AFE_SRAM_SIZE` describe the on-chip audio SRAM window available to the AFE.
- `AUDIO_TOP_CON*`, `AUDIO_TOP_STA*`, `PWR*_TOP_CON*`, and `ASYS_TOP_CON` name top-level audio power, timing, and clock control offsets.
- `AFE_IRQ*`, `ASYS_IRQ*`, and `ADSP_IRQ_*` macros describe MCU, ASYS, and DSP interrupt control/status/clear registers.
- `AFE_CONN*`, `AFE_CONN_*BIT*`, and secure `AFE_SECURE_MASK_CONN*` macros model the hardware interconnect matrix and its secure-domain masks.
- `AFE_DL*`, `AFE_UL*`, `AFE_MEMIF_*`, and checksum/latency monitor macros define memory-interface DMA windows and diagnostics.
- `AFE_ADDA*`, `AFE_ADDA6*`, `MTKAIF_*`, `AFE_DMIC_*`, `PCM_INTF_*`, `AFE_MPHONE_*`, `ETDM_*`, and `AFE_DPTX_*` bitfield helpers define codec, digital mic, PCM, TDM/eTDM, and DisplayPort audio programming values.
- `AFE_MAX_REGISTER` gives a maximum register offset for regmap-style bounds checking.

## Control Flow

There is no runtime control flow in this file. Driver control flow elsewhere uses these constants as stable register offsets and masks when calling register access helpers such as regmap reads, writes, and masked updates. The macro layout loosely follows hardware blocks: top controls and IRQs first, then converters/routing/memifs, secure ranges, and finally field masks/helpers.

## Dependencies

The header relies on common Linux bitfield macros such as `BIT()` and `GENMASK()` being available before or through the including C file. It is specific to MT8195 audio hardware and is expected to be consumed by MT8195 AFE, DAI, clock, interrupt, and routing implementation files.

## Integration Points

- Regmap configuration can use `AFE_MAX_REGISTER` to bound valid MMIO offsets.
- PCM/memif code maps FE buffers through `AFE_DL*`, `AFE_UL*`, and `AFE_MEMIF_*` offsets.
- DAI code programs ADDA, MTKAIF, DMIC, PCM, TDM/eTDM, SPDIF, and DPTX registers through the named offsets and field macros.
- Power management and clock code use top-control and APLL tuner macros to save/restore or gate hardware state.
- Secure audio code can use the secure mask register ranges to isolate protected routing paths.

## Risks

- Register offsets and bit positions are hardware ABI: a wrong value can silently corrupt audio routing, DMA, clocks, or interrupt handling.
- The file is very broad, so duplicate-looking names across ADDA, ADDA6, eTDM, secure mask, and connection banks must not be substituted casually.
- Macros with value parameters generally do not validate input ranges; callers must pass hardware-valid channel counts, sample formats, and selector values.
- Because it is a pure header, build coverage only catches syntax and missing macro dependencies, not semantic register mistakes.

## Test/Build Signals

- This file is compile-checked indirectly by MT8195 audio driver builds that include it.
- Useful validation signals are successful ASoC driver compilation, regmap max-register acceptance, and runtime smoke tests for playback, capture, interrupt period elapsed handling, suspend/resume restore, and every DAI block that consumes these macros.
- Hardware validation is essential because most failures would appear as no audio, wrong channel routing, underruns, stuck interrupts, or suspend/resume regressions rather than standalone unit-test failures.
