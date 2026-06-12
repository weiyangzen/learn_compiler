# Research: sources/linux/sound/soc/fsl/fsl_asrc.h

## Purpose

This header defines the register map, bit fields, clock enums, public configuration structs, and ASRC-private SoC state used by the Freescale/NXP ASRC core driver. It is the hardware-specific companion to the generic pair/common definitions in `fsl_asrc_common.h`.

## Important APIs and Data Structures

- Register offsets such as `REG_ASRCTR`, `REG_ASRCNCR`, `REG_ASRCSR`, `REG_ASRDx()`, `REG_ASRMCR()`, and `REG_ASRFST()` describe ASRC control, clock, FIFO, ratio, and memory control registers.
- Bitfield helpers such as `ASRCTR_ASRCE()`, `ASRCNCR_ANCi()`, `ASRCSR_AICS()`, `ASRCDRi_AICP()`, `ASRMCRi_INFIFO_THRESHOLD()`, and `ASRFSTi_OUTPUT_FIFO_FILL()` abstract register packing.
- `enum asrc_inclk` and `enum asrc_outclk` enumerate hardware clock source ids across older SSI/ESAI/SPDIF sources and newer i.MX8/i.MX95 SAI/HDMI/AUD clocks.
- `enum asrc_word_width` maps PCM widths to ASRC word-width encodings.
- `struct asrc_config` is the per-conversion/pair configuration consumed by `fsl_asrc_config_pair()`.
- `struct asrc_req`, `struct asrc_querybuf`, `struct asrc_convert_buffer`, and `struct asrc_status_flags` document control-plane shapes for ASRC-style conversion/status handling.
- `enum asrc_error_status` defines sticky pair error flags set by the ASRC IRQ handler.
- `struct fsl_asrc_soc_data`, `struct fsl_asrc_pair_priv`, and `struct fsl_asrc_priv` define SoC feature flags, pair-private config storage, ASRCK clocks, clock maps, and cached ASRCFG bits.

## Control Flow

The header itself has no executable flow, but its definitions are consumed in fixed paths. Probe in `fsl_asrc.c` selects clock maps and SoC data, then ASRC PCM and M2M paths fill `struct asrc_config`. `fsl_asrc_config_pair()` uses this header to validate formats and rates, translate clock enums through SoC maps, program channel counts and dividers, set FIFO watermarks, configure word widths, and enable ideal-ratio mode when requested.

## Dependencies

This file includes `fsl_asrc_common.h` and depends on ALSA PCM format types visible through the including C files. Bitfield helpers assume Linux `BIT()` and integer types are available through the kernel include chain. The clock enum values must stay synchronized with the clock-map arrays in `fsl_asrc.c` and with device-tree clock naming for ASRC instances.

## Integration Points

- `fsl_asrc.c` uses nearly every register and bitfield macro for regmap access.
- `fsl_asrc_m2m.c` depends indirectly on `struct asrc_config`, error flags, FIFO constants, and M2M watermarks through common ASRC hooks.
- Machine-card ASRC settings eventually become `asrc->asrc_rate` and `asrc->asrc_format`, then participate in `struct asrc_config`.
- Device-tree clock source choices and SoC clock-map arrays must use indexes within `ASRC_CLK_MAP_LEN`.

## Risks

- Clock enum values act as indexes into fixed-length clock-map arrays. Adding enum values without updating maps can create out-of-bounds or invalid clock selection if used by configuration.
- Many macros use shifts based on pair index and assume valid pair values A to C for this hardware path.
- `ASRCFG_INIRQi` and `ASRCFG_NDPRi` macros are defined without an explicit macro parameter in their replacement text; use patterns must be reviewed carefully when modifying.
- Format width encodings are hardware-specific; mapping ALSA formats incorrectly will cause channel data corruption.
- Constants such as buffer sizes and thresholds are shared assumptions with DMA and M2M logic.

## Test and Build Signals

- Header changes should be built with all ASRC C files because macro misuse will usually appear as compile errors or wrong register packing.
- Tests should exercise all pair indexes, 8/16/24-bit input handling, 16/24-bit output handling, ideal-ratio and internal-ratio clock paths, and all SoC clock maps that reference enum values.
- Static review should check that new register macros preserve 32-bit register width and regmap stride assumptions.
