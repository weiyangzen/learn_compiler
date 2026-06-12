# Research: sources/linux/sound/hda/codecs/side-codecs/cirrus_scodec.c

## Purpose
This file implements a small shared helper library for Cirrus HDA side-codecs. Its exported function reads a speaker ID from GPIOs described either as a fixed GPIO index or as `spk-id-gpios` properties partitioned per amplifier.

## Important APIs/Data Structures
The only public API implemented here is `cirrus_scodec_get_speaker_id(struct device *dev, int amp_index, int num_amps, int fixed_gpio_id)`, exported in the `SND_HDA_CIRRUS_SCODEC` namespace. It uses GPIO descriptor APIs including `gpiod_count()`, `gpiod_get_index()`, `gpiod_get_value_cansleep()`, and `gpiod_put()`.

## Control Flow
If `fixed_gpio_id` is nonnegative, the function reads a single unnamed GPIO at that index and returns its value. Otherwise it counts named `spk-id` GPIOs, requires the count to divide evenly by `num_amps`, computes the base index for `amp_index`, reads that amplifier's GPIO slice, and combines bit values into an integer speaker ID. Missing GPIOs return `-ENOENT`; descriptor and read errors are returned directly.

## Dependencies
The file depends on Linux GPIO consumer APIs, device debug logging, module support, and its local header `cirrus_scodec.h`.

## Integration Points
The helper is selected by side-codec drivers that need Cirrus speaker-ID parsing, and the KUnit test in `cirrus_scodec_test.c` imports the same namespace. Bus or amplifier drivers can use the returned ID to choose firmware, tuning, or calibration variants.

## Risks
The function assumes the named GPIO list is ordered by amplifier and evenly divisible by the amplifier count. Incorrect ACPI/software-node ordering can silently produce wrong IDs. Shared GPIO configurations are represented by repeated references, so firmware descriptions must be precise. A `num_amps` value of zero would be invalid input and is not defended locally.

## Test/Build Signals
Build signals include successful module export and namespace import by dependents. Runtime signals include debug logs showing GPIO discovery and speaker ID values. KUnit coverage in `cirrus_scodec_test.c` exercises no-GPIO, per-amp, and shared-GPIO layouts.
