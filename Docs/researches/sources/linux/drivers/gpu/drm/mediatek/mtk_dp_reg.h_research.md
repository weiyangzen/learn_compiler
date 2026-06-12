# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_dp_reg.h

## Purpose

This header defines the register offsets, bit masks, field masks, and constant values used by the MediaTek DisplayPort/eDP transmitter driver. It is the hardware register contract consumed by `mtk_dp.c`.

## Important APIs/Data Structures

- The file contains no functions or structs; its interface is a collection of preprocessor constants.
- Register groups cover PHY/global/lane calibration, top power/reset/IRQ controls, encoder 0 video/audio/MSA fields, encoder 1 SDP/audio/FIFO fields, transmitter HPD/training/IRQ fields, and AUX channel registers.
- HPD status bits are exposed as `MTK_DP_HPD_DISCONNECT`, `MTK_DP_HPD_CONNECT`, and `MTK_DP_HPD_INTERRUPT`.
- Composite constants such as `DP_AUX_P0_3640_VAL` and `DP_ENC1_P0_3368_VAL` encode repeated write values for interrupt clearing and encoder setup.
- Audio divider constants differ for MT8195 and MT8188 and are selected by `mtk_dp_data` in `mtk_dp.c`.

## Control Flow

- There is no runtime control flow in this header.
- `mtk_dp.c` uses these constants to drive regmap reads, writes, and `regmap_update_bits()` calls during probe, AUX transfers, link training, HPD handling, video enable, and audio setup.
- Register layout comments divide the address space into PHY, TOP, ENC0, ENC1, TRANS, and AUX regions, which mirrors the operational phases in the DP driver.

## Dependencies

- The macros assume Linux `BIT()` and `GENMASK()` are available from the including C file's headers.
- The values are tightly coupled to the MediaTek DP hardware programming model and the regmap stride/max-register setup in `mtk_dp.c`.

## Integration Points

- `mtk_dp.c` includes this header directly and uses it as the sole local source of DP register names.
- PHY calibration constants map eFuse-derived values from `mtk_dp.c` into PHY bias and lane impedance fields.
- AUX constants define command, address, FIFO, reply, timeout, and completion bits used by the DRM DP AUX adapter.
- Encoder and transmitter constants map DRM mode, bus format, training pattern, audio, and HPD state into hardware fields.

## Risks

- Any wrong mask or shift silently corrupts neighboring hardware fields because most driver writes are masked updates.
- Some constants encode SoC-specific audio divider semantics; using MT8195 values on MT8188 or the reverse would misprogram audio timing.
- The visible header contains a duplicate definition of `AUDIO_SOURCE_MUX_DP_ENC1_P0_MASK`, which is harmless only if identical but still a maintenance warning.
- The header relies on include-order-provided `BIT` and `GENMASK`; standalone inclusion without the usual Linux bitops headers would fail.

## Test/Build Signals

- Compilation of `mtk_dp.c` is the primary build signal for macro availability, duplicate definitions, and field names.
- Register-level tests or hardware traces should confirm that AUX IRQ clear, HPD IRQ clear/mask, lane count, training pattern, MSA, color format, and audio enable writes hit expected offsets and masks.
- Review signals include checking all `*_MASK` values against the datasheet before changing grouped register writes.
