# Research: sources/linux/sound/soc/codecs/88pm860x-codec.h

## Purpose
This header provides 88PM860x audio register addresses, detection/short bit definitions, clock-direction constants, and exported jack-detection function prototypes for the 88PM860x codec driver.

## Important APIs and Data Structures
The register definitions cover PCM interface registers, I2S interface registers, equalizer and gain registers, DAC/ADC offsets, analog input selection, audio supplies, ADC/DAC enable and calibration registers, short detection, and PLL adjustment. Clock direction constants are `PM860X_CLK_DIR_IN` and `PM860X_CLK_DIR_OUT`.

Detection bit definitions include `PM860X_DET_HEADSET`, `PM860X_DET_MIC`, `PM860X_DET_HOOK`, `PM860X_SHORT_HEADSET`, `PM860X_SHORT_LINEOUT`, and `PM860X_DET_MASK`.

The exported APIs are `pm860x_hs_jack_detect()` for headphone, hook, headset-short, and lineout-short reporting, and `pm860x_mic_jack_detect()` for microphone reporting.

## Control Flow
This header has no executable flow. It supplies constants consumed by `88pm860x-codec.c` and declarations consumed by machine drivers or other codec users.

## Dependencies
The prototypes mention `struct snd_soc_component` and `struct snd_soc_jack`, so includers must already have or tolerate declarations for ASoC component and jack types. The register constants assume the 88PM860x MFD register map and are used with the MFD I2C/regmap accessors in the C file.

## Integration Points
`88pm860x-codec.c` includes this header for all codec register names and exports the declared jack helpers. Machine drivers can include this header to configure jack detection once they have a codec component and `snd_soc_jack` objects.

## Risks
The header exposes raw register addresses and status-bit meanings, so mismatches with the underlying MFD register map would affect every control path. No forward declarations are present for the ASoC structs in the prototypes, relying on include order in consumers. Detection constants are separate from ALSA `SND_JACK_*` masks and must be translated by users through the helper arguments.

## Test and Build Signals
Compile-time validation occurs when both the codec source and any machine drivers include the header. Runtime validation is indirect: jack helper calls should enable the expected hardware detection bits and produce ASoC jack reports from IRQ status changes.
