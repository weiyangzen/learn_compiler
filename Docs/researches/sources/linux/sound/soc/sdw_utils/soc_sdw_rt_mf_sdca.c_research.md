# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt_mf_sdca.c

## Purpose
This file adds speaker DAPM routes for Realtek multifunction SDCA codecs RT712, RT721, and RT722 when they expose amplifier functions through the generic SoundWire machine driver.

## Important APIs/Data Structures
- `CODEC_NAME_SIZE` limits codec-name extraction to six bytes.
- `rt712_spk_map[]`, `rt721_spk_map[]`, and `rt722_spk_map[]` define codec-specific speaker routes.
- `struct codec_route_map` binds a codec name to route array and size.
- `codec_routes[]` is the route lookup table.
- `asoc_sdw_rt_mf_sdca_spk_rtd_init()` is the exported runtime init.

## Control Flow
The runtime init copies `dai->name` into a short codec-name buffer, looks it up in `codec_routes[]`, and rejects unsupported names with `-EINVAL`. On success it adds the selected route array to the card DAPM context and logs route-add failures.

## Dependencies
Depends on ASoC DAPM/control APIs, SoundWire headers, and SoundWire utility declarations. `soc_sdw_utils.c` uses this helper for RT712/RT721/RT722 SDCA amp DAI entries.

## Integration Points
The file connects generic `Speaker` card widgets to codec-specific SPK/SPOL/SPOR widgets registered by codec components. It is part of multifunction codec support where a single SoundWire part may expose jack, amp, and mic endpoints.

## Risks
The codec-name extraction is short and assumes names like `rt712` fit exactly. Any codec DAI naming drift causes route lookup failure. Route names are hard-coded and must stay aligned with codec DAPM widgets.

## Test/Build Signals
Runtime success is route creation without `failed to get codec name and route map` or `failed to add rt sdca spk map` errors. Build verifies exported symbol resolution from the SoundWire utility table.
