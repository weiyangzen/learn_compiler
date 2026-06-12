# Research: sources/linux/sound/soc/codecs/rt1308-sdw.h

## Purpose

`rt1308-sdw.h` is the private header for the RT1308 SoundWire amplifier driver. It supplies SoundWire-oriented register defaults, SDW register address composition helpers, and the private driver state used by `rt1308-sdw.c`.

## Important APIs and Data Structures

- `rt1308_reg_defaults[]` is the default regmap cache image for SoundWire control and RT1308 vendor register windows.
- `RT1308_SDW_OFFSET` and `RT1308_SDW_OFFSET_BYTE0` through `BYTE3` define the base SDW vendor register window.
- `RT1308_SDW_RESET` composes the RT1308 reset register through the SoundWire offset and RT1308 register index.
- `struct rt1308_sdw_priv` stores the ASoC component, regmap, SoundWire slave, latest bus params, initialization flags, channel-slot settings, hardware version, and optional BQ parameter buffer/count.

## Control Flow

The header has no executable control flow. It is included after `rt1308.h`, so register defaults can compose addresses with RT1308 base register macros such as `RT1308_DATA_PATH`, `RT1308_DAC_SET`, `RT1308_POWER`, and `RT1308_POWER_STATUS`. `rt1308-sdw.c` consumes the default table when constructing its regmap and uses the private structure across probe, attach, stream setup, PM, and DAPM callbacks.

## Dependencies

This header depends on RT1308 register names from `rt1308.h` being visible before the default table is compiled. Its structure members require SoundWire, regmap, and ASoC types to be included by the C file.

## Integration Points

- `rt1308_sdw_regmap` uses `rt1308_reg_defaults`.
- Reset and power/DAC register accesses in `rt1308-sdw.c` use the SDW offset macros to address RT1308 registers through SoundWire.
- Optional platform tuning in `rt1308_sdw_parse_dt()` writes through `bq_params` and `bq_params_cnt` stored here.

## Risks

- This is a private header with a `static const` default table; including it from multiple C files would duplicate the table.
- Default-table addresses mix plain SoundWire registers and vendor-offset RT1308 registers, so adding entries requires preserving the address encoding convention.
- `bq_params` has only a byte buffer and count; validation must happen in the C file before triple-based register writes.

## Test and Build Signals

- Compile coverage should catch missing `rt1308.h` macro dependencies and type include assumptions.
- Runtime regcache behavior depends on these defaults matching the hardware reset state closely enough for cache sync after suspend/resume.
- Tests that read back muted DAC, power, and data-path defaults after probe can validate the most important default entries.
