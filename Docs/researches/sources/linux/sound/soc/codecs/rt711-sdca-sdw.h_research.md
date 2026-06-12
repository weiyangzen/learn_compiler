# Research: sources/linux/sound/soc/codecs/rt711-sdca-sdw.h

## Purpose
`rt711-sdca-sdw.h` supplies the normal and MBQ regmap default tables for the RT711 SDCA SoundWire transport driver. These defaults seed the cached regmaps used by `rt711-sdca-sdw.c` and cover SDCA controls, HID/jack-related defaults, vendor blocks, function-unit mute/volume, platform gain, and MBQ tuning registers.

## Important APIs and Data Structures
- `rt711_sdca_reg_defaults[]` is the default table for the 8-bit SoundWire/SDCA regmap.
- `rt711_sdca_mbq_defaults[]` is the default table for the 16-bit MBQ regmap.
- Defaults include raw addresses like `0x201a`, `0x2230`, `0x2fxx`, MBQ blocks like `0x2000009`, `0x5800000`, `0x610003f`, and SDCA controls built with `SDW_SDCA_CTL(...)`.
- The tables include jack codec and mic array mute/volume controls, requested power state defaults, and platform function-unit gains.

## Control Flow
- There is no executable flow in this header.
- Probe in `rt711-sdca-sdw.c` passes these arrays to `devm_regmap_init_sdw()` and `devm_regmap_init_sdw_mbq()`.
- PM resume uses regcache sync against these defaults when restoring the two regmaps.

## Dependencies
- Includes `<linux/regmap.h>` and `<linux/soundwire/sdw_registers.h>` for `struct reg_default` and `SDW_SDCA_CTL`.
- It relies on entity, function number, channel, and control macros from `rt711-sdca.h`, which is included by the C file before this header.

## Integration Points
- `rt711-sdca-sdw.c` consumes both arrays in its regmap configs.
- Codec-level controls and DAPM paths outside this file depend on these cached defaults matching real reset state.
- The readable and volatile filters in `rt711-sdca-sdw.c` must stay aligned with every register listed here.

## Risks
- Defaults in the wrong regmap table can cause width mismatches: normal regmap values are 8-bit while MBQ values are 16-bit.
- Missing a volatile declaration for status-like defaults can make regcache return stale SDCA/HID/jack state.
- Changing function-unit mute/volume defaults affects user-visible initial mixer state after probe and resume.
- Because this header uses SDCA macros, include ordering matters if moved or included elsewhere.

## Test and Build Signals
- Build validates macro availability and initializer types.
- Runtime validation should compare initial mixer mute/volume state, jack codec power state, MBQ gain controls, and resume-restored values.
- Regcache trace/debugging is useful after changes to ensure both normal and MBQ caches sync expected registers only.
