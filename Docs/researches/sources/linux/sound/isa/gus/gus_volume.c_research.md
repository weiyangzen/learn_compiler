# Research: sources/linux/sound/isa/gus/gus_volume.c

## Purpose

`gus_volume.c` provides GF1 volume and frequency conversion helpers and owns the compiled attenuation lookup table. These helpers translate ALSA-style linear values and sample rates into GF1 register encodings.

## Important APIs/Data Structures

- `__GUS_TABLES_ALLOC__` causes `gus_tables.h` to define `snd_gf1_atten_table`, which this file exports.
- `snd_gf1_lvol_to_gvol_raw()` converts a linear 0-65535 volume into GF1 exponent/mantissa format.
- `snd_gf1_translate_freq()` converts a 16x frequency value into the GF1 frequency-control register using `gus->gf1.playback_freq`.
- Disabled helper blocks document reverse volume conversion, ramp-rate calculation, vibrato, pitchbend, and frequency computation formulas.

## Control Flow

Volume conversion clamps the input, chooses an exponent based on the magnitude, computes a mantissa scaled to eight bits, and returns the GF1 raw register value. Frequency translation shifts the input down, clamps very low frequencies, detects overflow, and scales by the current playback frequency selected for the active GF1 voice count.

## Dependencies

- Includes `gus_tables.h` in allocation mode and exports `snd_gf1_atten_table` for synth users.
- Uses `struct snd_gus_card` for device logging and playback frequency.
- Called by PCM and synth paths when programming voice pitch and volume registers.

## Integration Points

- `gus_pcm.c` uses `snd_gf1_lvol_to_gvol_raw()` for PCM playback volume controls and `snd_gf1_translate_freq()` when starting voices.
- `gus_main.c` exports conversion helpers for other modules.
- The attenuation table is explicitly exported for `snd-gus-synth`.

## Risks

- Conversion math is hardware-specific; small changes can produce audible volume or pitch regressions.
- Frequency conversion depends on `gus->gf1.playback_freq`, which changes with active voice count and enhanced mode.
- Overflow handling logs an error and saturates in a non-obvious way, so callers should avoid passing invalid frequencies.
- Large disabled code blocks may be mistaken for active implementation.

## Test/Build Signals

- Build should export `snd_gf1_atten_table`, `snd_gf1_lvol_to_gvol_raw()`, and `snd_gf1_translate_freq()` through the shared GUS module.
- PCM playback should preserve pitch across configured voice counts.
- Mixer volume tests should verify monotonic perceived volume across the 0-127 PCM control range.
