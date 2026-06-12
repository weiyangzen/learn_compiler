# Research: sources/linux/sound/soc/tegra/tegra210_i2s.h

## Purpose
This header defines the Tegra210 and Tegra264 I2S register layouts, bit fields, FIFO/slot constants, stream-path enum, SoC metadata, and runtime state structure used by the I2S ASoC implementation.

## Important APIs/Data Structures
- Tegra210 register offsets for RX, TX, global enable/reset/clock/status, control, timing, slot, clock trim, and CYA registers.
- Tegra264-specific shifted offsets for TX path, global control/status, FIFO access modes, PIO/status registers, and pad macro status.
- Bit fields for data offset, FSYNC width, enable, frame format, edge control, master enable, LRCK polarity, loopback, sample bit size, timing bit count, and soft reset.
- FIFO and slot constants: RX FIFO depth, default FIFO threshold, Tegra210/Tegra264 slot masks, TX/control offsets, and max channel counts.
- `enum tegra210_i2s_path`: indexes conversion controls for RX and TX paths.
- `struct tegra_i2s_soc_data`: per-SoC register/component and field-offset metadata.
- `struct tegra210_i2s`: runtime clock, regmap, format, conversion, slot, FIFO, and loopback state.

## Control Flow
This file is declarative. The C file uses these constants to choose register offsets for Tegra210 versus Tegra264, validate regmap access, program DAI format and timing, size DAI channel capabilities, and index per-path conversion state.

## Dependencies
- Consumed by `tegra210_i2s.c`, which provides Linux and ALSA type definitions.
- Relies on Linux `BIT()` macro via included kernel headers in the implementation.
- The structure types reference `struct regmap_config` and `struct snd_soc_component_driver`.

## Integration Points
- SoC data in the C file maps these offsets into shared logic, especially `tx_offset` and `i2s_ctrl_offset`.
- `fsync_width_mask` and shift constants allow one FSYNC width control to work across Tegra210 and Tegra264 field positions.
- Slot masks set the maximum TDM slots accepted by `set_tdm_slot`.
- Max channel constants control DAI capabilities and CIF helper selection.

## Risks
- Tegra264 shifts TX/global registers significantly; any wrong offset in SoC data or constants would cause reset, CIF, or timing writes to hit the wrong register.
- FSYNC width field width differs between generations; controls must respect the SoC-specific mask and shift.
- Default slot masks are broad, so invalid user TDM masks are clipped rather than rejected.
- The stream path enum must stay aligned with arrays in `struct tegra210_i2s`.

## Test/Build Signals
- Build checks the register constants through regmap switch ranges and sample-format/timing code.
- Runtime validation should compare register traces for Tegra210 and Tegra264 to ensure offset application is correct.
- TDM and FSYNC tests should verify slot mask clipping, FSYNC width programming, and max-channel behavior on both SoC layouts.
