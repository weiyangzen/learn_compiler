# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt_dmic.c

## Purpose
This file appends Realtek SoundWire DMIC information to the ASoC card component string, with special handling for RT1320/RT1321 SDCA SmartMic function counts.

## Important APIs/Data Structures
- `asoc_sdw_rt_dmic_rtd_init()` is the exported runtime init callback.
- Uses `struct sdw_slave` and `sdca_data.function[]` to inspect SDCA function types.
- Uses `SDCA_FUNCTION_TYPE_SMART_MIC` to count smart microphone functions.

## Control Flow
The callback derives a microphone name from `component->name_prefix`, mapping `rt714` to `rt715-sdca` for compatibility. If the component device is an RT1320/RT1321 SoundWire peripheral, it iterates all card components, finds matching part IDs, and counts peripherals exposing a SmartMic function. It appends either `mic:<name> cfg-mics:<count>` or just `mic:<name>` to `card->components`.

## Dependencies
Depends on SoundWire type helpers, SDCA function definitions, ASoC card/runtime structures, and SoundWire utility declarations. `soc_sdw_utils.c` wires this callback into multiple Realtek mic-capable entries.

## Integration Points
The resulting `card->components` string informs user-space configuration, especially RT1320/RT1321 mic-count selection. It complements endpoint parsing in `soc_sdw_utils.c`, which also uses SDCA function information to decide endpoint presence.

## Risks
Counting depends on all relevant components being registered on the card by runtime init time. The RT714 naming special case is user-space compatibility sensitive. If BIOS SDCA data is absent or incomplete, RT1320/RT1321 mic counts can be wrong.

## Test/Build Signals
Runtime signals include debug output of the final `card->components` and correct `cfg-mics` count on RT1320/RT1321 systems. Build coverage requires SDCA function symbols and SoundWire helper declarations.
