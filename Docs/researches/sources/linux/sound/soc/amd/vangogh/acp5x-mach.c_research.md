# Research: sources/linux/sound/soc/amd/vangogh/acp5x-mach.c

## Purpose

`acp5x-mach.c` is the Vangogh ASoC machine driver for Valve-style systems using NAU8821 headset codec plus either CS35L41 or MAX98388 stereo speaker amplifiers. It selects the correct card by DMI, defines DAI links, jack handling, DAPM routes, constraints, and codec clock setup.

## Important APIs/Data Structures

- `DRV_NAME` is `acp5x_mach`.
- DAI links connect `acp5x_i2s_playcap.0` to NAU8821 and `acp5x_i2s_playcap.1` to speaker codecs through platform `acp5x_i2s_dma.0`.
- `acp5x_8821_ops`, `acp5x_cs35l41_play_ops`, and `acp5x_max98388_play_ops` set startup constraints and codec clocks.
- `acp5x_8821_35l41_card` and `acp5x_8821_98388_card` describe two board variants.
- `acp5x_vg_quirk_table` maps Valve Jupiter to CS35L41 and Valve Galileo to MAX98388.

## Control Flow

Probe selects a card from the DMI table, allocates `struct acp5x_platform_info`, attaches it as card driver data, and registers the chosen card. NAU8821 startup forces SP instance, 48 kHz, stereo, and 32-bit samples. Speaker startup forces HS playback, 48 kHz, and stereo. NAU8821 init creates a headset jack and enables codec jack detection. DAPM platform-clock events switch NAU8821 sysclk/PLL state. CS35L41 hw_params sets amplifier sysclk for 48 kHz playback.

## Dependencies

The file depends on ALSA SoC, DAPM, jack APIs, DMI, ACPI/I2C/GPIO headers, `nau8821.h`, and `acp5x.h` for platform-info and instance constants.

## Integration Points

`pci-acp5x.c` creates the `acp5x_mach` platform device. `acp5x-i2s.c` and `acp5x-pcm-dma.c` consume the machine's instance selection through card driver data. Codec component names must match ACPI-enumerated NAU8821, CS35L41, or MAX98388 devices.

## Risks

Unsupported DMI systems return `-ENODEV`, so this driver is intentionally board-specific. Codec component names are hard-coded and must match firmware enumeration. NAU8821 and speaker constraints are fixed to 48 kHz stereo, limiting other modes. Shared `acp5x_platform_info` is updated by startup callbacks and must be set before lower-level hw_params.

## Test/Build Signals

Build signals include platform alias `acp5x_mach`, codec references, and both card definitions. Runtime signals include DMI selecting the expected card, headset jack creation, card registration as `acp5x` or `acp5x-max98388`, and successful playback/capture constraints on SP/HS links.
