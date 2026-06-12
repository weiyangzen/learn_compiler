# Research: sources/linux/drivers/net/wireless/ti/wlcore/ini.h

## Purpose
`ini.h` defines the wl12xx/wl128x NVS/INI binary layout for calibration, radio, FEM, clock, smart-reflex, RSSI compensation, and per-band power-limit data. It describes the structures used to parse or generate board-specific nonvolatile settings consumed by the driver/firmware.

## Important APIs and Data Structures
- General parameter structs are `wl1271_ini_general_params` and `wl128x_ini_general_params`, with clock, wakeup, DC/DC, dual-mode, FEM, general settings, and smart-reflex arrays.
- 2.4 GHz and 5 GHz static band structs capture trace loss and RSSI process compensation for wl1271 and wl128x variants.
- FEM structs define per-rate and per-channel power limits, BIP reference values, TX power detector offsets, TX bias arrays, temperature offsets for wl128x, insertion loss, and thermal/degraded thresholds.
- NVS file containers are `struct wl1271_nvs_file` and `struct wl128x_nvs_file`, both beginning with the fixed 468-byte NVS section followed by INI sections.
- Constants define channel counts, rate group counts, sub-band counts, FEM module mapping, legacy file size, and low-power/general setting bits.

## Control Flow
This header has no executable flow. Consumers treat the packed structs as binary file overlays: read NVS/INI bytes, choose the wl1271 or wl128x layout, map FEM module indexes with `WL12XX_FEM_TO_NVS_ENTRY()`, and pass extracted calibration/configuration data toward firmware or NVS generation.

## Dependencies
The header depends on kernel integer/endian types and `BIT()`. It is independent of the command and ACX headers but feeds the same hardware bringup domain by defining persistent board calibration data.

## Integration Points
The structures integrate with wlcore/wl12xx NVS loading and firmware initialization code outside this file set. They complement `conf.h`: `conf.h` represents runtime driver configuration, while `ini.h` represents board/radio calibration and FEM-specific data that firmware expects.

## Risks
All structs are packed binary file formats. Any field movement, padding change, or constant change can make existing NVS files unreadable or misprogram radio calibration. FEM module compression maps four logical modules into two NVS entries; incorrect mapping can apply wrong power limits. Variant differences between wl1271 and wl128x layouts are substantial and must not be conflated.

## Test and Build Signals
Compile checks ensure generated sizes and field names are valid for NVS consumers. Runtime validation requires loading known wl1271/wl128x NVS files, accepting legacy sizes where supported, and observing successful firmware calibration/radio bringup with correct 2.4/5 GHz power behavior.
