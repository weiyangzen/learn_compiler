# Research: sources/linux/sound/soc/codecs/rt711-sdw.h

## Purpose
This header provides the default register cache image for the non-SDCA RT711 SoundWire codec driver.

## Important APIs/data structures
The main data structure is `rt711_reg_defaults[]`, a static array of `struct reg_default` entries. It covers HDA verb shadow registers, vendor/private register windows, amplifier gain/mute defaults, pin and stream state, and other codec-specific SoundWire-visible addresses used by the logical regmap in `rt711-sdw.c`.

## Control flow
There is no runtime control flow in the header. During probe, `rt711-sdw.c` references this table in `rt711_regmap`, allowing regmap to seed the cache before hardware attachment. PM paths later depend on these cached defaults when switching cache-only mode and syncing selected regions.

## Dependencies
The header assumes `struct reg_default` is available through the including C file's regmap include. It is included by `rt711-sdw.c` and is paired with readability/volatility filters in that file.

## Integration points
`rt711_regmap` uses this table as `.reg_defaults` with `REGCACHE_MAPLE`. The component driver in `rt711.c` indirectly depends on these defaults for mixer, DAPM, and stream control cache behavior before the SoundWire slave is fully initialized.

## Risks
Bad defaults can cause regcache to restore invalid state on resume or mask hardware reset values. Because this table is coupled to `rt711_readable_register()` and `rt711_volatile_register()`, adding or removing registers requires updating both the table and access policy consistently.

## Test/build signals
Compile signals are successful inclusion and valid `ARRAY_SIZE(rt711_reg_defaults)` use. Runtime signals include clean regcache sync on resume, no attempts to cache volatile-only addresses incorrectly, and stable mixer/jack/stream state after suspend and reattach.
