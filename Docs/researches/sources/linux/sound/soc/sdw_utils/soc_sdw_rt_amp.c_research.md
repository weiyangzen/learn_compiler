# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt_amp.c

## Purpose
This file supports Realtek SoundWire amplifiers RT1308, RT1316, RT1318, and RT1320 in generic ASoC machine drivers. It adds speaker routes, applies DMI-specific BQ coefficient properties, provides RT1308 I2S clock programming, and manages software-node cleanup.

## Important APIs/Data Structures
- `struct rt_amp_platform_data` points to BQ parameter arrays and their counts.
- `dmi_platform_data[]` maps Dell SKUs to coefficient tables from `soc_sdw_rt_amp_coeff_tables.h`.
- `rt_amp_add_device_props()` injects `realtek,bq-params` and `realtek,bq-params-cnt`.
- `rt1308_map[]`, `rt1316_map[]`, `rt1318_map[]`, and `rt1320_map[]` provide two-codec speaker route sets.
- `soc_sdw_rt1308_i2s_ops` exposes `rt1308_i2s_hw_params()`.
- Exported init/rtd/exit helpers manage amp setup and teardown.

## Control Flow
Runtime speaker init picks a route table from the DAI name and adds the first or second pair of routes according to component name prefix `-1` or `-2`. `asoc_sdw_rt_amp_init()` increments amp count on playback links and, once two amps are known, finds both SoundWire devices by link codec names and adds DMI-derived software nodes. Exit removes nodes and releases stored device references.

## Dependencies
Depends on DMI, SoundWire device lookup, ASoC DAPM/control APIs, the coefficient header, and RT1308 clock constants from the local codec header include.

## Integration Points
`soc_sdw_utils.c` uses these callbacks for Realtek amp codec entries and calls exit through its DAI-link cleanup loop. The injected software-node properties are consumed by codec drivers before or during component probe.

## Risks
`rt_amp_add_device_props()` copies coefficient bytes into a stack array and passes it into a property entry; correctness depends on software-node property copying semantics. If the first device succeeds and the second lookup defers, the first reference is retained until a later cleanup. Route selection defaults unknown names to RT1320.

## Test/Build Signals
Build coverage requires coefficient arrays and RT1308 constants to resolve. Runtime validation includes DMI-matched property creation, correct two-amp routes, successful RT1308 PLL/SYSCLK setup, and balanced software-node cleanup.
