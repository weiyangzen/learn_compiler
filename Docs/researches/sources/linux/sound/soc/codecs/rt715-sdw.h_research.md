# Research: sources/linux/sound/soc/codecs/rt715-sdw.h

## Purpose
This header supplies the legacy RT715 SoundWire driver's regmap default table. It seeds the logical codec regmap with initial values for SoundWire control registers, HD-A verb-visible registers, vendor/private registers, converter formats, amplifier gains, mux selections, and configuration defaults.

## Important APIs/Data Structures
The sole data structure is `static const struct reg_default rt715_reg_defaults[]`. Entries cover low SoundWire/MIPI-style addresses, vendor debug/HD-A readback regions, connection-selection verbs, stream IDs, pin widget controls, configuration defaults for DMIC nodes, PCM format registers, gain/mute registers, and the vendor index register `0x752039`.

## Control Flow
The header has no executable control flow. `rt715-sdw.c` includes it and passes `rt715_reg_defaults` plus `ARRAY_SIZE(rt715_reg_defaults)` into the logical `rt715_regmap` configuration. Regcache uses these values before hardware is available and during suspend/resume synchronization.

## Dependencies
It relies on `struct reg_default` from regmap, included before use by the C file. The addresses correspond to constants and custom SoundWire/HD-A translation behavior in `rt715.h` and `rt715-sdw.c`.

## Integration Points
The defaults integrate directly with the maple regcache in `rt715_regmap`. They determine the initial software-visible state for ASoC controls and are used when the codec core switches the regmap to cache-only mode before SoundWire attach.

## Risks
Default values must match the readable register filter and the custom register translator. Stale defaults can make ALSA controls report incorrect initial mute, volume, stream, or mux state before the first hardware sync. Because the array is in a header as `static const`, including it in multiple C files would duplicate storage; in this subset it is consumed only by the SoundWire wrapper.

## Test/Build Signals
Compilation validates the table type. Runtime validation should compare regcache defaults against post-reset hardware values, verify initial mute/gain states, and check that suspend/resume restores cached HD-A-format and mux registers.
